# Change history and lessons learned

## v1.0: udev only
- Two udev rules: `bConfigurationValue:="0"`, then `RUN+="sh -c 'sleep 1; echo 3 > …'"`. Plus the `ndp_to_end` rule.
- **Problems the owner reported:**
  1. ModemManager wasn't a dependency.
  2. After boot there was no mobile interface until `systemctl status ModemManager` was run. That command shouldn't start anything, so the likely real cause is a race: MM probed the modem mid-switch (or wasn't running yet) and didn't look again.
  3. Shutdown and reboot waited exactly 1 min 30 s (systemd's default stop timeout).

## v2.0: systemd service
- The udev rule only tags the device → `SYSTEMD_WANTS=hp-lt4132.service`. No blocking work in udev.
- The service has `Wants=`/`After=ModemManager.service`, switches the modem, waits for `cdc-wdm`, then runs `mmcli --scan-modems`.
- Static `multi-user.target.wants` symlink, so it also runs at every boot without `systemctl enable`.
- ModemManager drop-in `TimeoutStopSec=8s`.
- `depends+=modemmanager`.
- **Result (owner):** all three problems solved. The mobile network appears after a short, noticeable delay.

## v2.1: Fedora-style path
- Research showed Fedora relies on usb_modeswitch + usb_modeswitch-data (entry `03f0:a31d`, `Configuration=0`). The owner confirmed that Arch's package has the same rule and data.
- `depends+=usb_modeswitch`. `hp-lt4132-switch` now waits up to 10 s for usb_modeswitch to reach cfg 3 before switching the modem itself, so the two never write `bConfigurationValue` at the same time.
- **Disproven on hardware (2026-12-09), before v2.1 was installed**: with only usb_modeswitch (no hp-lt4132-udev), boots −1 and 0 both left the modem **unconfigured (Cfg 0)**. Journal: `usb_modeswitch: switch device 03f0:a31d` → interfaces disconnect → `usb_modeswitch@1-3.service: Main process exited, code=killed, status=15/TERM` → a second instance finishes in ~20 ms doing nothing. Cause: `/usr/lib/udev/usb_modeswitch` runs `systemctl --no-block restart usb_modeswitch@%k.service`; the config change made by the first run fires a `change` uevent, the rule matches again, and the restart kills the run that was halfway through. So v2.1 would always have wasted the 10 s wait, and our own 0 → 3 writes would have restarted usb_modeswitch, giving two writers.

## v2.2: single owner, switch before ModemManager
Findings from the journals of boots −4 … 0 (2026-12-09):
- `70-hp-lt4132.rules:16` used `ATTR{…}:="Y"`; udev warned `ATTR key takes '==', '!=', or '=' operator, assuming '='` every boot. Fixed to `=`.
- **Boot delay is ModemManager ↔ modem, not our service.** v2.0 boot: switch done and `cdc-wdm0` ready at 12.1 s; MM registered the modem at ~47 s after `[modem0] port cdc-wdm0 timed out 2 consecutive times`. The v1 boots show the same ~35 s gap. The v1 symptom "only appears after `systemctl status ModemManager`" was almost certainly this delay (the command happened to be run at ~47 s).
- `mmcli --scan-modems` was useless: MM answered `port context already scheduled`; it already handles udev hotplug itself.
- MM (running before the switch) probed configuration 2 and that probe was cancelled (`couldn't check support … Operation was cancelled`).
- **Shutdown culprit confirmed**: `ModemManager.service: Killing process … (ModemManager)` and `(mbim-proxy) with signal SIGKILL` at the end of boot −2, i.e. the 8 s drop-in kicked in. Probably the same MBIM non-response as the probe timeouts.

Changes:
- New `41-hp-lt4132-no-modeswitch.rules`: `RUN="/usr/bin/true"` for the 03f0:a31d usb_device, which replaces the RUN list built by `40-usb_modeswitch.rules` for this device only. `usb_modeswitch` dropped from `depends`.
- `hp-lt4132.service`: `After=` → `Before=ModemManager.service` (still `Wants=`). MM starts after the switch, so it never probes cfg 2.
- `hp-lt4132-switch`: no usb_modeswitch wait; no 10 s wait for the device to appear (it would now delay MM on every boot; a late device gets its own udev add event); `udevadm settle --timeout=5` after `cdc-wdm` appears; rescan removed. Handles an unconfigured modem (empty `bConfigurationValue`).
- `hp-lt4132-check`: `--timeline`, `--mm-debug on|off` (temporary drop-in in `/etc`), shows signal quality/access tech, warns if usb_modeswitch ran.
- **Result (owner, 2026-12-09):** works with no manual steps; the GNOME mobile toggle appears on its own after boot. Journal: switch 2 → 3 at 10.0 s, `cdc-wdm0` at 11.7 s, service done at 13.36 s, `Starting Modem Manager` at 13.36 s (MM never saw cfg 2). No `usb_modeswitch` lines and no udev warning about `lt4132.rules`. MM: probe done at 17.5 s, `port cdc-wdm0 timed out 2 consecutive times` at 49.0 s, then registered on LTE at 50.4 s with `signal quality: 96% (recent)`. NM connected fine (78 s). Shutdown of the previous boot: MM + `mbim-proxy` still SIGKILLed after 8 s.
- Remaining ~32 s MM gap and 8 s shutdown kill are inside ModemManager/libmbim, not this package.

## Ideas considered and rejected
- Editing `/usr/lib/udev/rules.d/40-usb_modeswitch.rules`: it's owned by another package and gets overwritten on upgrade. (v2.2 overrides its RUN for our device from our own rules file instead.)
- Relying on usb_modeswitch (v2.1): its systemd restart-on-change kills its own switch (see v2.1).
- Enabling ModemManager in the install scriptlet: against Arch packaging practice. `Wants=` from our service does the same job.
- `RemainAfterExit=yes` on the service: it would stop the service from running again after resume or hotplug.
