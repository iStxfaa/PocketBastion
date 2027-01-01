<a id="pocketlab-boot-top"></a>

# PocketLab - Boot

Termux:Boot triggers the startup once. [runit](https://wiki.termux.com/wiki/Termux-services) (`termux-services`) keeps services alive.

<br />

## Table of Contents

* [Prerequisites](#prerequisites)
* [Requirements](#requirements)
  + [Setup](#setup)
  + [Installing](#installing)
* [Checks](#checks)
* [Troubleshooting](#troubleshooting)

---

<br />

## Prerequisites

> [!IMPORTANT]
> [PocketDroid](https://github.com/iStxfaa/PocketDroid/) setted.

<br />

## Requirements

### Setup

* _Get the [**Boot Startup Script**](https://github.com/iStxfaa/PocketDroid/blob/main/PocketLab/boot/startup)_

```bash
set -euo pipefail
curl -fSLo /data/data/com.termux/files/home/.termux/boot/pocketdeck https://github.com/iStxfaa/PocketDroid/blob/main/PocketLab/boot/startup
chmod u+x /data/data/com.termux/files/home/.termux/boot/pocketdeck
```

<br />

### Installing

```bash
install -Dm700 startup /data/data/com.termux/files/home/.termux/boot/startup
```

<br />

## Checks

After booting at least once, you can check the logs

```bash
cat /data/data/com.termux/files/home/.termux/latest-boot.log
```

or

```bash
ls /data/data/com.termux/files/usr/var/log/boot/
cat /data/data/com.termux/files/usr/var/log/boot/latest.log
```

<br />

## Troubleshooting

**start-services.sh failed**
```bash
pkg install termux-services
```


<br /> <p align="right">(<a href="#pocketlab-boot-top">&uarr; Back to top</a>)</p>
