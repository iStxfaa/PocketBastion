<a id="pocketlab-services-top"></a>

# PocketLab - Services

[runit](https://smarden.org/runit/) ([`termux-services`](https://wiki.termux.com/wiki/Termux-services)) handles and keeps services alive.

<br />

## Table of Contents

* [Prerequisites](#prerequisites)
* [Requirements](#requirements)
  + [Setup](#setup)
* [Services](#services)
* [Checks](#checks)
* [Troubleshooting](#troubleshooting)

---

<br />

## Prerequisites

> [!IMPORTANT]
> [PocketDroid](https://github.com/iStxfaa/PocketDroid/) succesfully set up. <br />
> Ensure [`termux-services`](https://wiki.termux.com/wiki/Termux-services) is actually installed and operable.

<br />

## Requirements

Termux-services has to be installed and working properly.

### Setup

* _Get and install the [**Service Bundles**](https://raw.githubusercontent.com/iStxfaa/PocketDroid/main/PocketLab/services/)_

```bash
set -euo pipefail

PREFIX="${PREFIX:-/data/data/com.termux/files/usr}"
BASE_URL="https://raw.githubusercontent.com/iStxfaa/PocketDroid/main/PocketLab/services"
SV_DIR="/data/data/com.termux/files/usr/var/service"
LOG_DIR="/data/data/com.termux/files/usr/var/log/sv"

mkdir -p "$SV_DIR" "$LOG_DIR"

# Install all four service bundles
for svc in vpn healthchecks knopdroid sshd; do
  dir="$SV_DIR/$svc"
  mkdir -p "$dir/log" "$LOG_DIR/$svc"

  curl -fSLo "$dir/.env.example" "$BASE_URL/$svc/.env.example"
  [ -f "$dir/.env" ] || cp "$dir/.env.example" "$dir/.env"

  for file in run finish; do
    curl -fSLo "$dir/$file" "$BASE_URL/$svc/$file"
    chmod u+x "$dir/$file"
  done

  ln -sf "$PREFIX/share/termux-services/svlogger" "$dir/log/run"
  ln -sfn "$LOG_DIR/$svc" "$dir/logs"
done

# Enable only one persistent remote-access service ("knopdroid" [RECOMMENDED] or "sshd")
ENABLE_REMOTE="knopdroid"
case "$ENABLE_REMOTE" in
  knopdroid)
    sv-enable knopdroid
    sv down sshd 2>/dev/null || true
    ;;
  sshd)
    sv-enable sshd
    sv down knopdroid 2>/dev/null || true
    ;;
  *)
    echo "Invalid ENABLE_REMOTE: $ENABLE_REMOTE" >&2
    exit 1
    ;;
esac
```

<br />

## Services

### VPN Bundle

* [**_VPN Service Files_**](https://github.com/iStxfaa/PocketDroid/tree/main/PocketLab/services/vpn)

### Health Checks Bundle

Smartly fixes and restarts down or broken services that their own service wont detect.

* [**_Health Checks Service Files_**](https://github.com/iStxfaa/PocketDroid/tree/main/PocketLab/services/healthchecks)

### Remote Access Bundle

Ensures KnopDroid's and SSHD's process are working correctly permanently.

* [**_KnopDroid Service Files_**](https://github.com/iStxfaa/PocketDroid/tree/main/PocketLab/services/knopdroid)
* [**_SSHD Service Files_**](https://github.com/iStxfaa/PocketDroid/tree/main/PocketLab/services/sshd)

<br />

## Checks

Check 
```bash
ls -R "/data/data/com.termux/files/usr/var/service/"
sv status vpn healthchecks knopdroid # or sshd
```

<br />

## Troubleshooting

**sv: command not found**
```bash
pkg install termux-services
```


<br /> <p align="right">(<a href="#pocketlab-services-top">&uarr; Back to top</a>)</p>
