## Enable Persistent Journal

By default, Sailfish OS does not store system logs persistently.
To enable persistent journaling, edit `/etc/systemd/journald.conf` as root (`devel-su`) and ensure the following options are set under the `[Journal]` section:

```ini
[Journal]
Storage=persistent
SplitMode=none
RateLimitBurst=0
SystemMaxUse=250M
RuntimeMaxUse=50M
```

This configuration:

* Keeps logs stored across reboots (`Storage=persistent`)
* Disables message rate limiting (`RateLimitBurst=0`)
* Limits log disk usage to 250 MB (system) and 50 MB (runtime)

After editing, **reboot**.

## Collect Logs

You can use a helper script to collect logs from the device.
Save the following as `getlogs.sh`, make it executable (`chmod +x getlogs.sh`), and run it as root (`devel-su ./getlogs.sh`).

```bash
#!/bin/sh
set -e

mkdir -p logs
cd logs

D=$(date +"%m%d%H%M")

/usr/libexec/droid-hybris/system/bin/logcat -d > logcat-$D
/usr/libexec/droid-hybris/system/bin/logcat -b radio -d > radio-$D
journalctl -b > journal-$D

binder-list -d /dev/hwbinder > hwbinder.txt
binder-list -d /dev/binder > binder.txt
```

The script will save:

* `logcat-*` → main Android logs
* `radio-*` → radio (RIL) logs
* `journal-*` → systemd journal for the current boot
* `binder.txt` and `hwbinder.txt` → current binder interface lists

## Retrieve Logs

You can then copy the `logs/` folder off the device using `scp` or `rsync`, for example:

```bash
scp -r defaultuser@<device-ip>:/home/defaultuser/logs .
```
