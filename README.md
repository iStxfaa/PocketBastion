<a id="top"></a>

# PocketDroid

Turn an Android phone into a Linux desktop, a hardened server node, or both, with Termux. Rootless where possible, and clear about where it isn't.

## Description

Give your Android device another life: a tiny desktop deck, or an affordable, lightweight self-hosting node in the palm of your hand.

<br />

## Table of Contents

* [Limitations](#limitations)
* [Requirements](#requirements)
* [Features](#features)
  + [Modes](#modes)
    - [Desktop](#desktop)
    - [Server](#server)
    - [Hybrid](#hybrid)
  + [Rootless](#rootless)
    - [Native](#native)
    - [Containers](#containers)
    - [Virtual Machines](#virtual-machines)
* [Setups](#setups)
  + [Deck](#deck)
  + [Lab](#lab)


---

<br />

## Limitations

> [!CAUTION]
> These environments are experimental. Expect bugs and missing or outdated packages. <br />
> Many Android devices ship an outdated Linux kernel. If the device is online, a VPN is required, not recommended: keep services behind WireGuard and never expose ports directly. A VPN reduces exposure — it does not patch the kernel. <br />
> User-space containers are not a security boundary so don't run untrusted workloads in udocker or PRoot.

* **Android fights long-running workloads.** Android 12+ kills "phantom" background processes; Doze and vendor battery optimizers suspend the rest. Exclude Termux from battery optimization, hold a wakelock (`termux-wake-lock`), and follow the phantom-process workaround in PocketLab.

<br />

## Requirements

> [!IMPORTANT]
> Android 7+ (arm64 device recommended) <br />
> [Termux](https://github.com/termux/termux-app) from F-Droid or GitHub — **not** the Play Store build  <br />
> Deck only: the [Termux:X11](https://github.com/termux/termux-x11) APK plus `pkg i x11-repo && pkg i termux-x11-nightly`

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

## Setups

### Deck

Turn your phone into a Linux "deck" with [PocketDeck](https://github.com/iStxfaa/PocketDroid/tree/main/PocketDeck).

### Lab

Turn your phone into a Linux "server" with [PocketLab](https://github.com/iStxfaa/PocketDroid/tree/main/PocketLab).

<br /><p align="right">(<a href="#top">&uarr; Back to top</a>)</p>
