<a id="top"></a>

# PocketLab

Turn a spare Android phone into a battery-backed, cellular-ready Termux home lab node: SSH, services, tunnels and hardening.

## Description

A guide to self-hosting a tiny, resilient home lab node on Android with Termux. It covers battery/UPS-style power habits, cellular failover/mobile data, SSH access, persistent background services, reverse tunnels and basic security hardening.

<br />

## Table of Contents

* [Suggestions](#suggestions)
* [Prerequisites](#prerequisites)
* [Requirements](#requirements)
  + [Setup](#setup)
    - [Termux:Boot](#termux-boot)
  + [Boot](#boot)
    - [VPN](#vpn-starter)
    - [Health Checks](#health-checks-starter)
    - [Remote Access](#remote-access-starter)
  + [Packages](#packages)
    - [Updating](#updating)
    - [Installing](#installing)
  + [Services](#services)
    - [VPN](#vpn)
    - [Health Checks](#health-checks-bundle)
    - [Remote Access](#remote-access-bundle)
* [Proof of Concept](#proof-of-concept-bundle)

---

<br />

## Suggestions

> [!TIP]
> Always run on tmux sessions to prevent connection drops.

<br />

## Prerequisites

> [!IMPORTANT]
> [Termux:Boot](https://wiki.termux.com/wiki/Termux:Boot) from [GitHub](https://github.com/termux/termux-boot/) [RECOMMENDED] or [F-Droid](https://f-droid.org/packages/com.termux.boot/) installed from the same source as Termux. <br />
> Battery optimization set to "unrestricted" for the Termux:Boot Application too.

<br />

## Requirements

### Setup

#### Termux Boot

* Install the previously downloaded `termux-boot-app_vX.Y.Z+github.debug.apk` _(GitHub)_ or `com.termux.boot_X.apk` _(F-Droid)_ then open it once.

<br />

### Boot

Make the boot scripts directory then add the scripts into it _(`~/.termux/boot/`)_

```bash
mkdir -p "/data/data/com.termux/files/home/.termux/boot/"
```

#### VPN Starter

Turns on the VPN's service and ensures properly works at boot.

* _Get the [**VPN Boot Script**](https://github.com/iStxfaa/PocketDroid/tree/main/PocketLab/boot/vpn)_

```bash
set -euo pipefail
curl -fSLo /data/data/com.termux/files/home/.termux/boot/vpn https://raw.githubusercontent.com/iStxfaa/PocketDroid/refs/heads/main/PocketLab/boot/vpn
chmod u+x /data/data/com.termux/files/home/.termux/boot/vpn
```

#### Health Checks Starter

Runs chron schedules to ensure the proper working of the services.

* _Get the [**Health Checks Boot Script**](https://github.com/iStxfaa/PocketDroid/tree/main/PocketLab/boot/healthchecks)_

```bash
set -euo pipefail
curl -fSLo /data/data/com.termux/files/home/.termux/boot/healthchecks https://raw.githubusercontent.com/iStxfaa/PocketDroid/refs/heads/main/PocketLab/boot/healthchecks
chmod u+x /data/data/com.termux/files/home/.termux/boot/healthchecks
```

#### Remote Access Starter

Turns on either KnopDroid's [RECOMMENDED] or SSHD's service and ensures properly works at boot.

* _Get the [**KnopDroid Boot Script**](https://github.com/iStxfaa/PocketDroid/tree/main/PocketLab/boot/knopdroid)_

```bash
set -euo pipefail
curl -fSLo /data/data/com.termux/files/home/.termux/boot/knopdroid https://raw.githubusercontent.com/iStxfaa/PocketDroid/refs/heads/main/PocketLab/boot/knopdroid
chmod u+x /data/data/com.termux/files/home/.termux/boot/knopdroid
```

* _Get the [**SSHD Boot Script**](https://github.com/iStxfaa/PocketDroid/tree/main/PocketLab/boot/sshd)_
```bash
set -euo pipefail
curl -fSLo /data/data/com.termux/files/home/.termux/boot/sshd https://raw.githubusercontent.com/iStxfaa/PocketDroid/refs/heads/main/PocketLab/boot/sshd
chmod u+x /data/data/com.termux/files/home/.termux/boot/sshd
```
<br />

### Packages

#### Updating

* Full system upgrade:
```bash
pkg update && pkg upgrade -y
```

#### Installing

* Termux Essentials:
```bash
pkg install tmux netcat-openbsd
```

* Termux Containers:
```bash
pkg install proot-distro udocker
```

* Termux Virtual Machines:
```bash
pkg install qemu-system-aarch64-headless
```

* Optional Remote Access:

[SSHDroid](https://github.com/iStxfaa/SSHDroid) [RECOMMENDED]
```bash
pkg install git rust clang make perl openssl openssh
git clone https://github.com/iStxfaa/SSHDroid
cd SSHDroid
cargo build --release -p knopdroid,passwdroid,sshd-watchdroid
```

[OpenSSH](https://openssh.org/)
```bash
pkg install openssh
```

<br />

### Services

Make the service's bundles directories then add the bundles into it _(`$PREFIX/var/service/`)_

```bash
mkdir -p "/data/data/com.termux/files/usr/var/log/sv/" "/data/data/com.termux/files/usr/var/service/"
```

#### VPN Bundle

* _Get the [**VPN Service Files**](https://github.com/iStxfaa/PocketDroid/tree/main/PocketLab/services/vpn)_

```bash
set -euo pipefail

mkdir -p "/data/data/com.termux/files/usr/var/service/vpn/"
curl -fSLo /data/data/com.termux/files/usr/var/service/vpn/.env https://raw.githubusercontent.com/iStxfaa/PocketDroid/refs/heads/main/PocketLab/services/vpn/.env.example
curl -fSLo /data/data/com.termux/files/usr/var/service/vpn/run https://raw.githubusercontent.com/iStxfaa/PocketDroid/refs/heads/main/PocketLab/services/vpn/run
curl -fSLo /data/data/com.termux/files/usr/var/service/vpn/finish https://raw.githubusercontent.com/iStxfaa/PocketDroid/refs/heads/main/PocketLab/services/vpn/finish
chmod u+x /data/data/com.termux/files/usr/var/service/vpn/{run,finish}

mkdir -p "/data/data/com.termux/files/usr/var/log/sv/vpn" "/data/data/com.termux/files/usr/var/service/vpn/log/"
ln -sf "/data/data/com.termux/files/usr/share/termux-services/svlogger" "/data/data/com.termux/files/usr/var/service/vpn/log/run"
ln -sfn "/data/data/com.termux/files/usr/var/log/sv/vpn" "/data/data/com.termux/files/usr/var/service/vpn/logs"
```

#### Health Checks Bundle

Smartly fixes and restarts down or broken services that their own service wont detect.

* _Get the [**Health Checks Service Files**](https://github.com/iStxfaa/PocketDroid/tree/main/PocketLab/services/healthchecks)_

```bash
set -euo pipefail

mkdir -p "/data/data/com.termux/files/usr/var/service/healthchecks/"
curl -fSLo /data/data/com.termux/files/usr/var/service/healthchecks/.env https://raw.githubusercontent.com/iStxfaa/PocketDroid/refs/heads/main/PocketLab/services/healthchecks/.env.example
curl -fSLo /data/data/com.termux/files/usr/var/service/healthchecks/run https://raw.githubusercontent.com/iStxfaa/PocketDroid/refs/heads/main/PocketLab/services/healthchecks/run
curl -fSLo /data/data/com.termux/files/usr/var/service/healthchecks/finish https://raw.githubusercontent.com/iStxfaa/PocketDroid/refs/heads/main/PocketLab/services/healthchecks/finish
chmod u+x /data/data/com.termux/files/usr/var/service/healthchecks/{run,finish}

mkdir -p "/data/data/com.termux/files/usr/var/log/sv/healthchecks" "/data/data/com.termux/files/usr/var/service/healthchecks/log/"
ln -sf "/data/data/com.termux/files/usr/share/termux-services/svlogger" "/data/data/com.termux/files/usr/var/service/healthchecks/log/run"
ln -sfn "/data/data/com.termux/files/usr/var/log/sv/healthchecks" "/data/data/com.termux/files/usr/var/service/healthchecks/logs"
```

#### Remote Access Bundle

Ensures KnopDroid's and SSHD's process are working correctly permanently.

* _Get the [**KnopDroid Service Files**](https://github.com/iStxfaa/PocketDroid/tree/main/PocketLab/services/knopdroid)_

```bash
set -euo pipefail

mkdir -p "/data/data/com.termux/files/usr/var/service/knopdroid/"
curl -fSLo /data/data/com.termux/files/usr/var/service/knopdroid/.env https://raw.githubusercontent.com/iStxfaa/PocketDroid/refs/heads/main/PocketLab/services/knopdroid/.env.example
curl -fSLo /data/data/com.termux/files/usr/var/service/knopdroid/run https://raw.githubusercontent.com/iStxfaa/PocketDroid/refs/heads/main/PocketLab/services/knopdroid/run
curl -fSLo /data/data/com.termux/files/usr/var/service/knopdroid/finish https://raw.githubusercontent.com/iStxfaa/PocketDroid/refs/heads/main/PocketLab/services/knopdroid/finish
chmod u+x /data/data/com.termux/files/usr/var/service/knopdroid/{run,finish}

mkdir -p "/data/data/com.termux/files/usr/var/log/sv/knopdroid" "/data/data/com.termux/files/usr/var/service/knopdroid/log/"
ln -sf "/data/data/com.termux/files/usr/share/termux-services/svlogger" "/data/data/com.termux/files/usr/var/service/knopdroid/log/run"
ln -sfn "/data/data/com.termux/files/usr/var/log/sv/knopdroid" "/data/data/com.termux/files/usr/var/service/knopdroid/logs"
```

* _Get the [**SSHD Service Files**](https://github.com/iStxfaa/PocketDroid/tree/main/PocketLab/services/sshd)_

```bash
set -euo pipefail

mkdir -p "/data/data/com.termux/files/usr/var/service/sshd/"
curl -fSLo /data/data/com.termux/files/usr/var/service/sshd/.env https://raw.githubusercontent.com/iStxfaa/PocketDroid/refs/heads/main/PocketLab/services/sshd/.env.example
curl -fSLo /data/data/com.termux/files/usr/var/service/sshd/run https://raw.githubusercontent.com/iStxfaa/PocketDroid/refs/heads/main/PocketLab/services/sshd/run
curl -fSLo /data/data/com.termux/files/usr/var/service/sshd/finish https://raw.githubusercontent.com/iStxfaa/PocketDroid/refs/heads/main/PocketLab/services/sshd/finish
chmod u+x /data/data/com.termux/files/usr/var/service/sshd/{run,finish}

mkdir -p "/data/data/com.termux/files/usr/var/log/sv/sshd" "/data/data/com.termux/files/usr/var/service/sshd/log/"
ln -sf "/data/data/com.termux/files/usr/share/termux-services/svlogger" "/data/data/com.termux/files/usr/var/service/sshd/log/run"
ln -sfn "/data/data/com.termux/files/usr/var/log/sv/sshd" "/data/data/com.termux/files/usr/var/service/sshd/logs"
```

<br />

## Proof of Concept

<img width="846" height="389" alt="Uptime" src="https://github.com/user-attachments/assets/18af1ff6-ddbe-494c-a00f-3b2f7b8af002" />

<br /> <p align="right">(<a href="#top">&uarr; Back to top</a>)</p>
