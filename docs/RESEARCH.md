# Research notes: HP lt4132 (Huawei ME906s-158, 03f0:a31d) on Linux

## Device and USB configurations
- The HP lt4132 is a rebranded Huawei ME906s-158. It's offered in HP EliteBook/ProBook G4/G5-era laptops.
- It exposes 3 configurations. The kernel's `usb_choose_configuration()` (drivers/usb/core/generic.c) prefers configurations with standard classes and ends up on **cfg 2**, which ModemManager can't drive. **Cfg 3 = MBIM (`cdc_mbim`)** works.
- Switching needs a deconfigure step: write `0`, wait, then write `3` to `bConfigurationValue`.
  - Tore Anderson, "Huawei ME906s-158 (a.k.a. HP lt4132): Linux and IPv6 support": https://fud.no/2017/07/31/huawei-me906s-hp-lt4132-linux-ipv6.html
  - How-to gist (EliteBook G5): https://gist.github.com/pshlos46/e68bd50e735848336047e84319396671

## Kernel fixes already upstream
- `net: cdc_mbim: apply "NDP to end" quirk to HP lt4132` (Tore Anderson, around 4.13; backported to 4.9 stable).
- `USB: serial: option: add HP lt4132` (Tore Anderson, Dec 2018, commit d57ec3c83b51; backported to stable).
  https://lore.kernel.org/patchwork/patch/1022928/
- Despite the NDP quirk, a Fedora user on kernel 5.9 and newer only got traffic after forcing `cdc_ncm/ndp_to_end=Y` via udev. We keep that rule; it only acts if the value is `N`.
- 2025: a proposed quirk `USB_QUIRK_CHOOSE_VENDOR_SPEC_CFG` (Ivan Hu, Canonical) for devices that need a non-default config. It isn't about this modem, but it's a possible route for a kernel-side fix (a quirk making the kernel pick cfg 3 directly).

## Distro bug reports
- Fedora: Bug 1901866, "HP lt4132 LTE/HSPA+ 4G Module doesn't work on 5.9 kernel and newer". Closed EOL Dec 2023 with **no fix**; the workaround in comment 8 is the udev rules.
  https://bugzilla.redhat.com/show_bug.cgi?id=1901866
- Ubuntu: LP #1707643 (NDP-to-end patch, Fix Released). https://bugs.launchpad.net/bugs/1707643
- FreeBSD: Bug 231909 (u3g support, fixed).
- Arch (LinuxQuestions, EliteBook 850 G5): adding a usb_modeswitch udev entry for 03f0:a31d was enough. That entry is now in Arch's package.
  https://www.linuxquestions.org/questions/linux-laptop-and-netbook-25/built-in-lte-pci-modem-on-hp-elitebook-850-g5-not-recognized-under-arch-linux-4175633493/

## Why Fedora works out of the box (best explanation)
- usb-modeswitch-data has had a `03f0:a31d` entry since **20170806**. Its data file says `Configuration=0`, meaning "pick the MBIM configuration automatically" (needs usb_modeswitch ≥ 2.5).
- Fedora ships `usb_modeswitch` + `usb_modeswitch-data` in its default desktop installs. Arch packages the same data (`/usr/share/usb_modeswitch/03f0:a31d`, rule at line 69 of `40-usb_modeswitch.rules`), but `usb_modeswitch` isn't installed by default.
- Not fully confirmed: we didn't verify Fedora's comps group membership for usb_modeswitch.
- **On this Arch machine it does not work** (2026-12-09): the switch is SIGTERMed by its own `systemctl restart usb_modeswitch@…` triggered by the change uevent the switch causes, leaving Cfg 0. See HISTORY v2.1. Whether Fedora avoids this (different wrapper/ordering) is unknown.
- A related report for the sibling HP lt4220 (03f0:0857): with `Configuration=0` in its data file, usb_modeswitch automatically switched it to cfg 3. https://bugs.launchpad.net/ubuntu/+source/usb-modeswitch/+bug/1800794/comments/7

## Shutdown hang (90 s)
- The systemd default `DefaultTimeoutStopSec=90s`. ModemManager has a long history of slow shutdowns with some modems (several Launchpad bugs). There's no specific upstream fix for ME906s/MBIM. We use a `TimeoutStopSec=8s` drop-in. Confirmed: ModemManager and its `mbim-proxy` child are the ones SIGKILLed at shutdown.

## GNOME icon
- gnome-shell (`misc/modemManager.js`) draws the cellular icon from ModemManager's `SignalQuality` property. Related bugs:
  - https://gitlab.gnome.org/GNOME/gnome-shell/-/issues/2433 (SignalQuality null → icon missing)
  - https://gitlab.gnome.org/GNOME/gnome-shell/issues/3203
  - KDE equivalent: https://bugs.kde.org/show_bug.cgi?id=442997 (icon stuck at 0 bars)
- MBIM modems in MM often show `signal quality: '0' (cached)`.

## Boot delay (~35 s after the switch)
- Seen in every boot (v1 and v2.0): `cdc-wdm0` exists ~1.5 s after the switch, but MM logs `[modem0] port cdc-wdm0 timed out 2 consecutive times` and only reaches `disabled → … → registered` ~35 s later.
- Open hypotheses: (1) firmware needs ~30 s after a configuration change before it answers MBIM; (2) MM times out on another port (AT on `ttyUSB0`, interface 3.2) or on a QMI-over-MBIM probe; (3) mbim-proxy. Next step: MM debug log (`hp-lt4132-check --mm-debug on`, reboot) and timing `mbimcli -d /dev/cdc-wdm0 -p --query-device-caps` right after a manual switch.
