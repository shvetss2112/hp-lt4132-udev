# hp-lt4132-udev

A complete fix for the **HP lt4132 LTE/HSPA+ 4G Module** (rebranded Huawei ME906s-158, USB ID `03f0:a31d`) on Arch Linux.

## Install

```sh
git clone https://github.com/shvetss2112/hp-lt4132-udev
cd hp-lt4132-udev
makepkg -si
```

Nothing else to do: the fix applies straight away and ModemManager is installed as a dependency. Then add a mobile broadband connection in NetworkManager (GUI, or `nmcli c add type gsm ifname '*' apn <your-apn>`).

## What it fixes

| Problem | Fix |
|---|---|
| The modem is in USB configuration 2, which ModemManager can't use | `hp-lt4132.service` switches it to configuration 3 (MBIM): reset to 0, pause, then set 3. It runs at boot, on hotplug and after resume |
| No mobile interface after boot | The switch runs as a systemd service (not inside udev), ordered **before** ModemManager, so ModemManager finds the MBIM modem on its first scan. The service pulls ModemManager in (`Wants=`), so it runs even if ModemManager isn't enabled |
| usb_modeswitch (if installed) leaves the modem unconfigured: its switch restarts and kills itself halfway | A udev rule (`41-hp-lt4132-no-modeswitch.rules`) keeps usb_modeswitch away from this one device. usb_modeswitch keeps working for all other devices |
| 1 min 30 s wait at shutdown or reboot | A ModemManager drop-in sets `TimeoutStopSec=8s` |
| Connected but no traffic (kernel 5.9 and newer) | A udev rule sets `cdc_ncm/ndp_to_end=Y` |

Known remaining issue: after the switch, ModemManager needs about 35 s before the modem answers its MBIM requests (`port cdc-wdm0 timed out`), so the mobile network appears with a delay. This is being investigated (`hp-lt4132-check --mm-debug on`).

## Files installed

```
/usr/lib/udev/rules.d/41-hp-lt4132-no-modeswitch.rules
/usr/lib/udev/rules.d/70-hp-lt4132.rules
/usr/lib/systemd/system/hp-lt4132.service
/usr/lib/systemd/system/multi-user.target.wants/hp-lt4132.service  (enabled at boot)
/usr/lib/systemd/system/ModemManager.service.d/10-hp-lt4132-timeout.conf
/usr/bin/hp-lt4132-switch
/usr/bin/hp-lt4132-check
```

## Troubleshooting

```sh
hp-lt4132-check              # USB config, network interface, ModemManager status, last switch log
sudo hp-lt4132-check --fix   # run the switch again now
hp-lt4132-check --timeline   # this boot: switch, ModemManager probing, with timestamps
hp-lt4132-check --shutdown   # which service slowed down the previous shutdown
sudo hp-lt4132-check --mm-debug on|off   # ModemManager debug logging (from its next start)
```

If `--shutdown` shows a service other than ModemManager timing out (for example NetworkManager), that service needs the same kind of timeout drop-in.

usb_modeswitch is no longer needed (before 2.2 it was a dependency). You can keep it for other devices or remove it with `sudo pacman -Rs usb_modeswitch`.

## Uninstall

```sh
sudo pacman -R hp-lt4132-udev
```
