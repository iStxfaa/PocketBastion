<a id="pocketlab-services-top"></a>

# PocketLab - Services

[runit](https://smarden.org/runit/) ([`termux-services`](https://wiki.termux.com/wiki/Termux-services)) handles and keeps services alive.
`$PREFIX/var/services/` _(`/data/data/com.termux/files/usr/var/services/`)_

<br />

## Table of Contents

* [Prerequisites](#prerequisites)
* [Requirements](#requirements)
  + [Setup](#setup)
* [Checks](#checks)
* [Troubleshooting](#troubleshooting)

---

<br />

## Prerequisites

> [!IMPORTANT]
> [PocketDroid](https://github.com/iStxfaa/PocketDroid/) succesfully set up. <br />
> [Startup Script](https://github.com/iStxfaa/PocketDroid/blob/main/PocketLab/boot/) to ensure proper services starting.

<br />

## Requirements

Install the previously downloaded `termux-boot-app_vX.Y.Z+github.debug.apk` _(GitHub)_ or `com.termux.boot_X.apk` _(F-Droid)_ then open it once. <br />
Turn battery optimization set to "unrestricted" from the Termux:Boot application settings, to prevent process killings.

### Setup

* _Get and install the [**Boot Startup Script**](https://raw.githubusercontent.com/iStxfaa/PocketDroid/main/PocketLab/boot/startup)_

```bash
set -euo pipefail

mkdir -p "/data/data/com.termux/files/home/.termux/boot/"
curl -fSLo "/data/data/com.termux/files/home/.termux/boot/startup" "https://raw.githubusercontent.com/iStxfaa/PocketDroid/main/PocketLab/boot/startup"
chmod 700 "/data/data/com.termux/files/home/.termux/boot/startup"
```

<br />

## Checks

After booting at least once, you can check the logs

```bash
cat "/data/data/com.termux/files/home/.termux/latest-boot.log"
```

or

```bash
ls "/data/data/com.termux/files/usr/var/log/boot/"
cat "/data/data/com.termux/files/usr/var/log/boot/latest.log"
```

<br />

## Troubleshooting

**start-services.sh failed**
```bash
pkg install termux-services
```


<br /> <p align="right">(<a href="#pocketlab-services-top">&uarr; Back to top</a>)</p>
