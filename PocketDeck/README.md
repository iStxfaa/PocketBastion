<a id="top"></a>

# PocketDeck

Turn an Android phone into a pocket Linux desktop with Termux, Termux:X11 and a Desktop Environment / Windows Manager.

<br />

## Table of Contents

* [Suggestions](#suggestions)
* [Prerequisites](#prerequisites)
* [Requirements](#requirements)
  + [Setup](#setup)
    - [Termux:X11](#termux-x11)
    - [Launcher](#launcher)
  + [Packages](#packages)
    - [Updating](#updating)
    - [Installing](#installing)
    - [Terminals](#terminals)
    - [Desktops](#desktops)
* [Troubleshoot](#troubleshoot)

---

<br />

## Suggestions

> [!TIP]
> A keyboard, mouse and external display make a big difference but are optional. <br />

<br />

## Prerequisites

> [!IMPORTANT]
> [Termux:X11](https://github.com/termux/termux-x11/) installed from the same source as Termux. <br />
> Battery optimization set to "unrestricted" for the Termux:X11 Application too.

<br />

## Requirements

### Setup

#### Termux X11

* Install the previously downloaded `termux-x11-default-release.apk` then open it once.

<br />

> [!NOTE]
> Audio uses anonymous TCP on `127.0.0.1`, so other apps on the phone can reach it. <br />
> Remove the `PULSE_SERVER` and `pactl` lines if you don't want that.

#### Launcher

* _Paste the [**Launcher script**](https://github.com/iStxfaa/PocketDroid/blob/main/PocketDeck/pocketdeck) into `$PREFIX/bin/pocketdeck`_

```bash
chmod u+x /data/data/com.termux/files/usr/bin/pocketdeck
```

<br />

### Packages

#### Updating

* Full system upgrade:
```bash
pkg update && pkg upgrade -y
```

#### Installing

```bash
pkg install x11-repo termux-x11-nightly
```

#### Terminals

Pick one or more.

* [Alacritty](https://alacritty.org/): _A fast, GPU-accelerated terminal._

```bash
pkg install alacritty
```

* [Ghostty](https://ghostty.org/): _A modern GPU-accelerated terminal. It may not start without working graphics acceleration._

```bash
pkg install ghostty
```

* [Aterm](https://aterm.io/): _A very light X11 terminal for low-end devices._

```bash
pkg install aterm
```

<br />

### Desktops

Install one desktop environment / window manager or more from below.

* [Cinnamon](https://wikipedia.org/wiki/Cinnamon_(desktop_environment))

```bash
pkg install cinnamon
```

* [XFCE](https://xfce.org/)

```bash
pkg install xfce4 xfce4-terminal
```

* [LXQt](https://lxqt-project.org/)

```bash
pkg install lxqt
```

* [i3](https://i3wm.org/)

```bash
pkg install i3 i3status dmenu
```

<br /> <div align="center">

| Desktops | Use case | Performance |
| --- | :-: | :-: |
| Cinnamon | _User-friendly_ | _Slowest_ |
| XFCE | _A good default_ | _High_ |
| LXQt | _A lighter Qt desktop_ | _Mid_ |
| i3 | _Keyboard-driven tiling_ | _Highest_ |

</div>

<br />

## Troubleshoot

### Black screen

Add `-legacy-drawing` after `:1`. If colours look swapped, try `-force-bgra`.

### The app doesn't pop up

If you start `pocketdeck` while Termux is in the background, grant Termux "Display over other apps".


<br /> <p align="right">(<a href="#top">&uarr; Back to top</a>)</p>
