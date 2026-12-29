<a id="top"></a>

# PocketBastion - Node

Turn a spare Android phone into a UPS-backed, cellular-ready Termux home lab node—SSH, services, tunnels, and hardening.

## Description
A comprehensive guide to self-hosting a tiny, resilient home lab node on Android with Termux. It covers battery/UPS-style power habits, cellular failover/mobile data, SSH access, persistent background services, reverse tunnels, and basic security hardening.

## Table of Contents

* [Suggestions](#suggestions)
* [Prerequesites](#prerequesites)
* [Requirements](#requirements)
  + [Setup](#setup)
    - [Boot](#boot)
    - [Repositories](#repositories)
    - [Storage](#storage)
  + [Packages](#packages)
    - [Updating](#updating)
    - [Installing](#installing)
* [Proofs](#proofs)

---

## Suggestions

> [!TIP]
> Fully wipe and format the mobile device data completely for a clean startup. <br />
> Unbloat and degooglize the dedicated node with a custom ROM as [LineageOS](https://lineageos.org/) or [GrapheneOS](https://grapheneos.org/). <br />
> Turn on "Disable child process restrictions" on Developer Settings (#adb-child-process) then ensure.  <br />
> Disable battery optimization and set them to "Unrestricted" for Termux and Termux:Boot.

## Prerequesites

> Android 9+ mobile device. <br />
> [Termux](https://termux.dev/en/) and [Termux:Boot](https://wiki.termux.com/wiki/Termux:Boot). <br />
> A lot of patience.

## Requirements

### Setup

#### Boot

Add this boot scripts in `~/.termux/boot/` _(`/data/data/com.termux/files/home/.termux/boot/`)_

* **[KnopDroid](https://github.com/iStxfaa/PocketBastion/tree/main/node/boot/knopdroid)** _(`~/.termux/boot/knopdroid`)_
* **[HealthChecks](https://github.com/iStxfaa/PocketBastion/tree/main/node/boot/healthcheck)** _(`~/.termux/boot/healthchecks`)_
* **[VPN](https://github.com/iStxfaa/PocketBastion/tree/main/node/boot/vpn)** _(`~/.termux/boot/vpn`)_

Allow the execution of the service starters
```bash
chmod u+x /data/data/com.termux/files/home/.termux/boot/{knopdroid,healthcheck,vpn}
```


#### Repositories

Pick your prefered zones for repo mirrors.

```bash
termux-change-repo
```


#### Storage

Optionally, mount your device storage into a directory at `~/storage/` _(`/data/data/com.termux/files/home/storage/`)_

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
pkg install termux-auth termux-services
pkg install tmux
```

* Termux Containers:
```bash
pkg install proot-distro
```

* [SSHDroid](https://github.com/iStxfaa/SSHDroid): 
```bash
cargo build --release --all-features
```

## Proof of Concept

<img width="846" height="389" alt="Uptime" src="https://github.com/user-attachments/assets/18af1ff6-ddbe-494c-a00f-3b2f7b8af002" />

## Troubleshoot

### ADB Child Process

Use `adb shell device_config get activity_manager max_phantom_processes` to validate after running a command from below

#### Android 12 (or fallback max limit)
```sh
adb shell device_config put activity_manager max_phantom_processes 2147483647
```

#### Android 12L–13+
```sh
adb shell "settings put global settings_enable_monitor_phantom_procs false"
```


<p align="right">(<a href="#top">&uarr; Back to top</a>)</p>
