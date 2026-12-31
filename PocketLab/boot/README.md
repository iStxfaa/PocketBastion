<a id="top"></a>

# PocketLab - Boot

Termux:Boot runs the `services` script after every reboot, and it runs your service starters.

## Directory

`~/.termux/boot/` _(`/data/data/com.termux/files/home/.termux/boot/`)_

```text
~/.termux/boot/
├── services
└── services.d/
    ├── healthchecks
    ├── knopdroid # or sshd
    └── vpn
```

## Scripts

### Services

`~/.termux/boot/services` takes a wake lock, starts `termux-services`, then runs each executable file in `services.d/` (`vpn > remote-access? > healthchecks`). A failed starter doesn't stop the others.

### Starters

| Starter | Path |
| --- | --- |
| VPN | `~/.termux/boot/services.d/vpn` |
| Health Checks | `~/.termux/boot/services.d/healthchecks` |
| Remote Access | `~/.termux/boot/services.d/knopdroid` or `~/.termux/boot/services.d/sshd` |

Each starter only needs to bring its service up:

```sh
#!/data/data/com.termux/files/usr/bin/sh
sv up vpn
```

Make every script executable:

```bash
chmod u+x ~/.termux/boot/services ~/.termux/boot/services.d/*
```

<br /> <p align="right">(<a href="#top">&uarr; Back to top</a>)</p>
