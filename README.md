<a id="pocketdroid-top"></a>

# PocketDroid

Turn an Android phone into a Linux desktop, a hardened server node, or both, with Termux. Rootless where possible, and clear about where it isn't.

## Description

Give your Android device another life: a tiny desktop deck, or an affordable, lightweight self-hosting node in the palm of your hand.

<br />

## Table of Contents

* [License](#license)
* [Limitations](#limitations)
* [Suggestions](#suggestions)
* [Prerequisites](#prerequisites)
* [Features](#features)
  + [Modes](#modes)
    - [Desktop](#desktop)
    - [Server](#server)
    - [Hybrid](#hybrid)
  + [Rootless](#rootless)
    - [Native](#native)
    - [Containers](#containers)
    - [Virtual Machines](#virtual-machines)
* [Requirements](#requirements)
  + [Setup](#setup)
    - [Termux](#termux)
    - [Repositories](#repositories)
  + [Packages](#packages)
    - [Updating](#updating)
    - [Installing](#installing)
  + [Post-Install](#post-install)
* [Setups](#setups)
  + [Deck](#deck)
  + [Lab](#lab)
* [Troubleshooting](#troubleshooting)
  + [Child Process](#child-process)

---

<br />

## License

Distributed under the GNU General Public License v3.0. See [`LICENSE`](LICENSE) for more information.

<br />

## Limitations

> [!CAUTION]
> These environments are experimental. Expect bugs and missing or outdated packages. <br />
> Many Android devices ship an outdated Linux kernel. If the device is online, a VPN is required, not recommended: keep services behind WireGuard and never expose ports directly. A VPN reduces exposure — it does not patch the kernel. <br />
> User-space containers are not a security boundary so don't run untrusted workloads in udocker or PRoot.

<br />

## Suggestions

> [!TIP]
> Back up your data, then fully wipe / factory reset the device for a clean startup. <br />
> Use a de-Googlized custom ROM such as [GrapheneOS](https://grapheneos.org/), [LineageOS](https://lineageos.org/) or [CalyxOS](https://calyxos.org/). <br />
> Or debloat your stock Android as much as possible with [AppManagerNG](https://github.com/SysAdminDoc/AppManagerNG).  <br />
> Set a charge limit of around 80% _(if the device supports charging control)_.

<br />

## Prerequisites

> [!IMPORTANT]
> Android 7+ (arm64 device recommended). <br />
> "Disable child process restrictions" enabled from Developer Options _(you may want to check #troubleshooting)_. <br />
> [Termux](https://termux.dev/) downloaded and installed from either [GitHub](https://github.com/termux/termux-app/) [RECOMMENDED] or [F-Droid](https://f-droid.org/packages/com.termux/) _(**NO** Play Store)_.  <br />
> Battery optimization set to "unrestricted" and allowed background running for the Termux application. <br />
> A lot of patience.

<br />

## Features

### Modes

One device, three operating modes `Desktop`, `Server` or `Hybrid`.

#### Desktop

* i3, Xfce or LXQt through Termux:X11.

#### Server

* SSH, persistent services, VPN access and reverse tunnels. High ports only without root.

#### Hybrid

* ephemeral or casual udocker containers alongside your tiny desktop — as safely as user space allows.

<br />

### Rootless

No root is required for the base setup. Root is only needed for hardware-accelerated VMs and real container isolation, and only where the kernel supports them. Workloads run in these ways:

#### Native

* Termux packages running directly on Android's kernel. Fastest option, smallest package selection.

#### Containers

* udocker — Docker/OCI containers in user space, no daemon _(`udocker`)_
* proot-distro — chroot-like Linux distro environments via PRoot _(`proot-distro`)_

<br />

> [!WARNING]
> Rootless QEMU uses TCG software emulation and could take minutes just to boot a vm. <br />
> Hardware acceleration (pKVM/AVF) requires root or the system Terminal on supported devices.

#### Virtual Machines

* Terminal-only _(`qemu-system-aarch64-headless`)_ [RECOMMENDED]
* VMs with a DE/WM over X11 _(`qemu-system-aarch64`, from `x11-repo`)_

<br /> <div align="center">

| Workload | Performance | Isolation |
| --- | :-: | :-: |
| Native | _Best_ | _None_ |
| Containers | _Reduced_ | _None to rely on_ |
| Virtual Machines | _Slowest_ | _Strongest_ |

</div>

<br />

## Requirements

### Setup

#### Termux

Install the previously downloaded `termux-app_vX.Y.Z+github-debug_universal.apk` _(GitHub)_ or `com.termux_X.apk` _(F-Droid)_ then open it. <br />
Allow background running from the Termux application settings, to prevent process killings. <br />
Turn battery optimization set to "unrestricted" from the Termux application settings, to prevent process killings.

#### Repositories

Pick your preferred mirrors.

```bash
termux-change-repo
```

<br />

> [!CAUTION]
> Exposing your device storage on a public-facing node is highly risky.

#### Storage

To share files between the device _("linked" at `/data/data/com.termux/files/home/storage/shared/`)_ and Termux

```bash
termux-setup-storage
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
pkg install termux-auth termux-services
```

<br />

### Post-Install
* Set a strong password
```bash
passwd
```

<br />

## Setups

### Deck

Turn your phone into a Linux "deck" with [PocketDeck](https://github.com/iStxfaa/PocketDroid/tree/main/PocketDeck).

### Lab

Turn your phone into a Linux "server" with [PocketLab](https://github.com/iStxfaa/PocketDroid/tree/main/PocketLab).

<br />

## Troubleshooting

### Child Process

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

<br /> <p align="right">(<a href="#pocketdroid-top">&uarr; Back to top</a>)</p>
