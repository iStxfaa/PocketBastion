<a id="pocketlab-top"></a>

# PocketLab

Turn a spare Android phone into a battery-backed, cellular-ready Termux home lab node: SSH, services, tunnels and hardening.

## Description

A guide to self-hosting a tiny, resilient home lab node on Android with Termux. It covers battery/UPS-style power habits, cellular failover/mobile data, SSH access, persistent background services, reverse tunnels and basic security hardening.

<br />

## Table of Contents

* [License](#license)
* [Limitations](#limitations)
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

## License

Distributed under the GNU General Public License v3.0. See [`LICENSE`](https://github.com/iStxfaa/PocketDroid/blob/main/LICENSE) for more information.

<br />

## Limitations

> [!CAUTION]
> These environments are experimental. Expect bugs and missing or outdated packages. <br />
> You can only run arm64 lightweight programs / servers.

<br />

## Suggestions

> [!TIP]
> Always run on tmux sessions to prevent connection drops. <br />
> Heavy and resource demandant programs will drain your battery, use on-demand deploying with KnopDroid.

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
set -euo pipefail

BASE_URL="https://raw.githubusercontent.com/iStxfaa/PocketDroid/main/PocketLab/boot"
BOOT_DIR="/data/data/com.termux/files/home/.termux/boot"
mkdir -p "$BOOT_DIR"

# Core boot scripts
for script in vpn healthchecks; do
  curl -fSLo "$BOOT_DIR/$script" "$BASE_URL/$script"
  chmod u+x "$BOOT_DIR/$script"
done

# Remote access — set to "knopdroid" [RECOMMENDED] or "sshd"
REMOTE_ACCESS="knopdroid"
curl -fSLo "$BOOT_DIR/$REMOTE_ACCESS" "$BASE_URL/$REMOTE_ACCESS"
chmod u+x "$BOOT_DIR/$REMOTE_ACCESS"
```

#### VPN Starter

Turns on the VPN's service and ensures properly works at boot.

* _Get the [**VPN Boot Script**](https://github.com/iStxfaa/PocketDroid/tree/main/PocketLab/boot/vpn)_

#### Health Checks Starter

Runs chron schedules to ensure the proper working of the services.

* _Get the [**Health Checks Boot Script**](https://github.com/iStxfaa/PocketDroid/tree/main/PocketLab/boot/healthchecks)_

#### Remote Access Starter

Turns on either KnopDroid's [RECOMMENDED] or SSHD's service and ensures properly works at boot.

* _Get the [**KnopDroid Boot Script**](https://github.com/iStxfaa/PocketDroid/tree/main/PocketLab/boot/knopdroid)_
or
* _Get the [**SSHD Boot Script**](https://github.com/iStxfaa/PocketDroid/tree/main/PocketLab/boot/sshd)_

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
set -euo pipefail

BASE_URL="https://raw.githubusercontent.com/iStxfaa/PocketDroid/main/PocketLab/services"
SV_DIR="/data/data/com.termux/files/usr/var/service"
LOG_DIR="/data/data/com.termux/files/usr/var/log/sv"

# Install all four service bundles
for svc in vpn healthchecks knopdroid sshd; do
  dir="$SV_DIR/$svc"
  mkdir -p "$dir/log" "$LOG_DIR/$svc"

  curl -fSLo "$dir/.env.example" "$BASE_URL/$svc/.env.example"
  [ -f "$dir/.env" ] || cp "$dir/.env.example" "$dir/.env"

  for file in run finish; do
    curl -fSLo "$dir/$file" "$BASE_URL/$svc/$file"
    chmod u+x "$dir/$file"
  done

  ln -sf "$PREFIX/share/termux-services/svlogger" "$dir/log/run"
  ln -sfn "$LOG_DIR/$svc" "$dir/logs"
done

# Enable only one remote-access service ("knopdroid" [RECOMMENDED] or "sshd")
ENABLE_REMOTE="knopdroid"
case "$ENABLE_REMOTE" in
  knopdroid)
    sv-enable knopdroid
    sv down sshd 2>/dev/null || true
    ;;
  sshd)
    sv-enable sshd
    sv down knopdroid 2>/dev/null || true
    ;;
  *)
    echo "Invalid ENABLE_REMOTE: $ENABLE_REMOTE" >&2
    exit 1
    ;;
esac
```

#### VPN Bundle

* _Get the [**VPN Service Files**](https://github.com/iStxfaa/PocketDroid/tree/main/PocketLab/services/vpn)_

#### Health Checks Bundle

Smartly fixes and restarts down or broken services that their own service wont detect.

* _Get the [**Health Checks Service Files**](https://github.com/iStxfaa/PocketDroid/tree/main/PocketLab/services/healthchecks)_

#### Remote Access Bundle

Ensures KnopDroid's and SSHD's process are working correctly permanently.

* _Get the [**KnopDroid Service Files**](https://github.com/iStxfaa/PocketDroid/tree/main/PocketLab/services/knopdroid)_
* _Get the [**SSHD Service Files**](https://github.com/iStxfaa/PocketDroid/tree/main/PocketLab/services/sshd)_

<br />

## Proof of Concept

<img width="846" height="389" alt="1 Month uptime proof" src="https://github.com/user-attachments/assets/18af1ff6-ddbe-494c-a00f-3b2f7b8af002" />

<br /> <p align="right">(<a href="#pocketlab-top">&uarr; Back to top</a>)</p>
