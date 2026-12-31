<a id="top"></a>

# PocketDroid

Turn an Android phone into a Linux desktop, a hardened server node, or both, with Termux. Rootless where possible, and clear about where it isn't.

## Description

Give your Android device another life: a tiny desktop deck, or an affordable, lightweight self-hosting node in the palm of your hand.

## Table of Contents

* [Limitations](#limitations)
* [Features](#features)
  + [Rootless](#rootless)
  + [Modes](#modes)
* [Setups](#setups)
  + [Deck](#deck)
  + [Lab](#lab)

---

## Limitations

> [!WARNING]
> These environments are experimental. Expect bugs and missing or outdated packages. <br />
> Most of Android devices use an outdated linux kernel, a VPN is required rather than recommended if online.


## Features

### Rootless

No root required for the base setup

#### Workloading

**Native**

**Containers**

* UDocker's user-space docker containers _(`udocker`)_
* PRoot's user-space environment _(`proot-distro`)_

**Virtual Machines**

* Terminal only _(`qemu-system-aarch64-headless`)_ [RECOMMENDED]
* VM's with DE and WM using X11 _(`qemu-system-aarch64`)_


### Modes

One device, three operationg modes

* **Desktop:** i3, Xfce or LXQt through Termux:X11.
* **Server:** SSH, persistent services, VPN access and reverse tunnels.
* **Hybrid:** Run udocker ephemeral or casual containers safely (as possible) wihtin your tiny desktop


## Setups

### Deck

Turn your phone into a Linux "deck" with [PocketDeck](https://github.com/iStxfaa/PocketDroid/tree/main/PocketDeck).


### Lab

Turn your phone into a Linux "server" with [PocketLab](https://github.com/iStxfaa/PocketDroid/tree/main/PocketLab).

<p align="right">(<a href="#top">&uarr; Back to top</a>)</p>
