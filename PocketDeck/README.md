<a id="top"></a>

# PocketDeck

Turn an Android phone into a pocket Linux desktop with Termux, Termux:X11 and i3, Xfce or LXQt.

## Table of Contents

* [Suggestions](#suggestions)
* [Prerequisites](#prerequisites)
* [Requirements](#requirements)
  + [Setup](#setup)
  + [Packages](#packages)
    - [Updating](#updating)
    - [Installing](#installing)
    - [Terminals](#terminals)
    - [Desktop](#desktop)
* [Launcher](#launcher)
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

Satisfying PocketDeck dependencies by

### Setup

```bash
pkg update && pkg upgrade -y
```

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

* Alacritty: _A fast, GPU-accelerated terminal._

```bash
pkg install alacritty
```

* Ghostty: _A modern GPU-accelerated terminal. It may not start without working graphics acceleration._

```bash
pkg install ghostty
```

* Aterm: _A very light X11 terminal for low-end devices._

```bash
pkg install aterm
```

<br />

### Desktop

Install one or more.

| Desktop | Best for | Install |
| --- | --- | --- |
| Xfce | A good default | `pkg install xfce4 xfce4-terminal` |
| LXQt | A lighter Qt desktop | `pkg install lxqt` |
| i3 | Keyboard-driven tiling | `pkg install i3 i3status dmenu xfce4-terminal` |

## Launcher

* _Paste the [**Launcher script**](https://github.com/iStxfaa/PocketDroid/tree/main/PocketDeck/launcher) into `$PREFIX/bin/pocketdeck`_

```bash
chmod u+x /data/data/com.termux/files/usr/bin/pocketdeck
```

Then run `pocketdeck xfce`, `pocketdeck lxqt` or `pocketdeck i3`, and `pocketdeck stop` when you're done.

> [!NOTE]
> Audio uses anonymous TCP on `127.0.0.1`, so other apps on the phone can reach it. Remove the `PULSE_SERVER` and `pactl` lines if you don't want that.

<br />

## Troubleshoot

### Black screen

Add `-legacy-drawing` after `:1`. If colours look swapped, try `-force-bgra`.

### The app doesn't pop up

If you start `pocketdeck` while Termux is in the background, grant Termux "Display over other apps".


<br /> <p align="right">(<a href="#top">&uarr; Back to top</a>)</p>
