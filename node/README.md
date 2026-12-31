<a id="top"></a>

# PocketBastion - Node

Turn a spare Android phone into a battery-backed, cellular-ready Termux home lab node: SSH, services, tunnels and hardening.

## Description
A guide to self-hosting a tiny, resilient home lab node on Android with Termux. It covers battery/UPS-style power habits, cellular failover/mobile data, SSH access, persistent background services, reverse tunnels and basic security hardening.

## Table of Contents

* [Suggestions](#suggestions)
* [Prerequisites](#prerequisites)
* [Requirements](#requirements)
  + [Setup](#setup)
    - [Repositories](#repositories)
    - [Storage](#storage)
  + [Packages](#packages)
    - [Updating](#updating)
    - [Installing](#installing)
  + [Boot](#boot)
* [Proof of Concept](#proof-of-concept)
* [Troubleshoot](#troubleshoot)
  + [ADB Child Process](#adb-child-process)

---

## Suggestions

> [!TIP]
> Back up your data, then fully wipe the device for a clean startup. <br />
> Debloat and de-Google the dedicated node with a custom ROM such as [LineageOS](https://lineageos.org/) or [GrapheneOS](https://grapheneos.org/). <br />
> If your device supports charging control, set a limit of around 80%.

## Prerequisites

> Android 9+ mobile device. <br />
> "Disable child process restrictions" enabled from Developer Options (you may check #adb-child-process). <br />
> [Termux](https://termux.dev/en/) and [Termux:Boot](https://wiki.termux.com/wiki/Termux:Boot), installed from the same source. <br />
> Battery usage set to "Unrestricted" for both apps. <br />
> A lot of patience.

## Requirements

Set up the environment before running any workload.

### Setup

#### Repositories

Pick your preferred mirrors.

```bash
termux-change-repo
```
### Boot

Open Termux:Boot once, then add these scripts to `~/.termux/boot/` _(`/data/data/com.termux/files/home/.termux/boot/`)_

* **[KnopDroid](https://github.com/iStxfaa/PocketBastion/tree/main/node/boot/knopdroid)** _(`~/.termux/boot/knopdroid`)_
* **[HealthChecks](https://github.com/iStxfaa/PocketBastion/tree/main/node/boot/healthcheck)** _(`~/.termux/boot/healthcheck`)_
* **[VPN](https://github.com/iStxfaa/PocketBastion/tree/main/node/boot/vpn)** _(`~/.termux/boot/vpn`)_

Make them executable, then reboot to test:
```bash
chmod u+x /data/data/com.termux/files/home/.termux/boot/{knopdroid,healthcheck,vpn}
```

#### Storage

> [!WARNING]
> Exposing your device storage on a public-facing node is highly risky.

To share files between the phone _("linked" at `/data/data/com.termux/files/home/storage/shared/`)_ and Termux

```bash
termux-setup-storage
```

### Packages

#### Updating

* Full system upgrade:
```bash
pkg update && pkg upgrade -y
```

#### Installing

* Termux Essentials:
```bash
pkg install openssh termux-auth termux-services tmux netcat-openbsd

# Optional Remote Access
pkg install openssh
```

* Termux Containers:
```bash
pkg install proot-distro
```

* [SSHDroid](https://github.com/iStxfaa/SSHDroid)
```bash
pkg install git rust clang make perl openssl
git clone https://github.com/iStxfaa/SSHDroid
cd SSHDroid
cargo build --release -p knopdroid,passwdroid,sshd-watchdroid
```


## Proof of Concept

<img width="846" height="389" alt="Uptime" src="https://github.com/user-attachments/assets/18af1ff6-ddbe-494c-a00f-3b2f7b8af002" />

## Troubleshoot

### ADB Child Process

Android 12+ can kill Termux's background processes. On Android 14+, try **Developer options → Disable child process restrictions** first. Otherwise, run the commands for your version from a computer with ADB.

#### Android 12
```sh
adb shell device_config set_sync_disabled_for_tests persistent
adb shell device_config put activity_manager max_phantom_processes 2147483647
adb shell device_config get activity_manager max_phantom_processes
```

The first command also stops Android from syncing other remote configuration.

#### Android 12L and 13+
```sh
adb shell settings put global settings_enable_monitor_phantom_procs false
adb shell settings get global settings_enable_monitor_phantom_procs
```

<p align="right">(<a href="#top">&uarr; Back to top</a>)</p>
