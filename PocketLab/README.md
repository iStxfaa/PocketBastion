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
    - [VPN](#vpn)
    - [Health Checks](#health-checks)
    - [Remote Access](#remote-access)
  + [Packages](#packages)
    - [Updating](#updating)
    - [Installing](#installing)
* [Proof of Concept](#proof-of-concept)

---

<br />

## Suggestions

> [!TIP]
> Always run on tmux sessions to prevent getting terminated.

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
mkdir -p /data/data/com.termux/files/home/.termux/boot/
```

#### VPN

Turns on the VPN's service and ensures properly works at boot.

* _Paste the [**VPN script**](https://github.com/iStxfaa/PocketDroid/tree/main/PocketLab/boot/vpn) into `~/.termux/boot/vpn`_

#### Health Checks

Runs chron schedules to ensure the proper working of the services.

* _Paste the [**Health Checks script**](https://github.com/iStxfaa/PocketDroid/tree/main/PocketLab/boot/healthchecks) into `~/.termux/boot/healthchecks`_

#### Remote Access

Turns on either KnopDroid's [RECOMMENDED] or SSHD's service and ensures properly works at boot.

* _Paste the [**KnopDroid script**](https://github.com/iStxfaa/PocketDroid/tree/main/PocketLab/boot/knopdroid) into `~/.termux/boot/knopdroid`_
* _Paste the [**SSHD script**](https://github.com/iStxfaa/PocketDroid/tree/main/PocketLab/boot/sshd) into `~/.termux/boot/sshd`_

Make them executable, then reboot to test:
```bash
chmod u+x /data/data/com.termux/files/home/.termux/boot/{knopdroid,sshd,healthcheck,vpn}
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

## Proof of Concept

<img width="846" height="389" alt="Uptime" src="https://github.com/user-attachments/assets/18af1ff6-ddbe-494c-a00f-3b2f7b8af002" />

<br /> <p align="right">(<a href="#top">&uarr; Back to top</a>)</p>
