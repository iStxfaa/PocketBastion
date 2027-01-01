<a id="pocketdeck-top"></a>

# PocketDeck

Turn an Android phone into a pocket Linux desktop with Termux, Termux:X11 and a Desktop Environment / Windows Manager.

<br />

## Table of Contents

* [License](#license)
* [Suggestions](#suggestions)
* [Prerequisites](#prerequisites)
* [Requirements](#requirements)
  + [Setup](#setup)
    - [Termux:X11](#x11)
    - [Launcher](#launcher)
  + [Packages](#packages)
    - [Updating](#updating)
    - [Installing](#installing)
    - [Desktops](#desktops)
    - [Terminals](#terminals)
* [Troubleshoot](#troubleshoot)

---

<br />

## License

Distributed under the GNU General Public License v3.0. See [`LICENSE`](https://github.com/iStxfaa/PocketDroid/blob/main/LICENSE) for more information.

<br />

## Suggestions

> [!TIP]
> A keyboard, mouse and external display make a big difference but are optional. <br />

<br />

## Prerequisites

> [!IMPORTANT]
> [Termux:X11](https://github.com/termux/termux-x11/) downloded. <br />
> Ensure battery optimization set to "unrestricted" and enabled background usage for the Termux:X11 Application too.

<br />

## Requirements

### Setup

#### X11

* _Install the previously downloaded `termux-x11-default-release.apk` then open it once._
* Turn background usage set to "enabled" from the Termux:X11 application settings, to prevent process killings.
* Turn battery optimization set to "unrestricted" from the Termux:X11 application settings, to prevent process killings.

#### Launcher

* _Get the [**Launcher**](https://github.com/iStxfaa/PocketDroid/blob/main/PocketDeck/pocketdeck)._

```bash
set -euo pipefail

PREFIX="/data/data/com.termux/files/usr"
BIN="$PREFIX/bin/pocketdeck"
curl -fSLo "$BIN" "https://raw.githubusercontent.com/iStxfaa/PocketDroid/main/PocketDeck/pocketdeck"
chmod u+x "$BIN"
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

#### Terminals

Pick one or more.

* [Alacritty](https://alacritty.org/) - _A fast, GPU-accelerated terminal._

```bash
pkg install alacritty
```

* [Ghostty](https://ghostty.org/) - _A modern GPU-accelerated terminal. It may not start without working graphics acceleration._

```bash
pkg install ghostty
```

* [Aterm](https://aterm.io/) - _A very light X11 terminal for low-end devices._

```bash
pkg install aterm
```

<br />

<br />

## Troubleshoot

### Black screen

Add `-legacy-drawing` after `:1`. If colours look swapped, try `-force-bgra`.

### The app doesn't pop up

If you start `pocketdeck` while Termux is in the background, grant Termux "Display over other apps".


<br /> <p align="right">(<a href="#pocketdeck-top">&uarr; Back to top</a>)</p>
