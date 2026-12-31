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
    - [Terminals](#terminals)
* [Desktop](#desktop)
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

### Alacritty

A fast, GPU-accelerated terminal.

```bash
pkg install alacritty
```

### Ghostty

A modern GPU-accelerated terminal. It may not start without working graphics acceleration.

```bash
pkg install ghostty
```

### Aterm

A very light X11 terminal for low-end devices.

```bash
pkg install aterm
```

## Desktop

Install one or more.

| Desktop | Best for | Install |
| --- | --- | --- |
| Xfce | A good default | `pkg install xfce4 xfce4-terminal` |
| LXQt | A lighter Qt desktop | `pkg install lxqt` |
| i3 | Keyboard-driven tiling | `pkg install i3 i3status dmenu xfce4-terminal` |

## Launcher

```bash
cat > $PREFIX/bin/deck <<'EOT'
#!/data/data/com.termux/files/usr/bin/bash
set -euo pipefail

usage="usage: deck {xfce|lxqt|i3|stop}"

stop() {
  am broadcast -a com.termux.x11.ACTION_STOP -p com.termux.x11 >/dev/null 2>&1 || true
  pkill -f com.termux.x11 || true
}

case "${1:-}" in
  xfce) session=xfce4-session ;;
  lxqt) session=startlxqt ;;
  i3)   session=i3 ;;
  stop) stop; exit 0 ;;
  *)    echo "$usage" >&2; exit 1 ;;
esac

command -v "$session" >/dev/null || { echo "deck: $session is not installed" >&2; exit 1; }

stop
termux-wake-lock
pulseaudio --start --exit-idle-time=-1
export PULSE_SERVER=127.0.0.1
pactl load-module module-native-protocol-tcp auth-ip-acl=127.0.0.1 auth-anonymous=1 >/dev/null 2>&1 || true

# Bring the Termux:X11 app to the front, then start the X server and session
am start --user 0 -n com.termux.x11/com.termux.x11.MainActivity >/dev/null
exec termux-x11 :1 -xstartup "dbus-launch --exit-with-session $session"
EOT
chmod u+x $PREFIX/bin/deck
```

Then run `deck xfce`, `deck lxqt` or `deck i3`, and `deck stop` when you're done.

> [!NOTE]
> Audio uses anonymous TCP on `127.0.0.1`, so other apps on the phone can reach it. Remove the `PULSE_SERVER` and `pactl` lines if you don't want that.

<br />

## Troubleshoot

### Black screen

Add `-legacy-drawing` after `:1`. If colours look swapped, try `-force-bgra`.

### The app doesn't pop up

If you start `deck` while Termux is in the background, grant Termux "Display over other apps".


<br /> <p align="right">(<a href="#top">&uarr; Back to top</a>)</p>
