# SysLinuxOS-Tools

Official **SysLinuxOS** APT repository, hosted on GitHub Pages and GPG-signed.
It distributes the SysLinuxOS packages, installable and upgradable via `apt`.

- **Repo URL:** <https://fconidi.github.io/SysLinuxOS-Tools>
- **Suite:** `tirreno` · **Component:** `main` · **Architecture:** `amd64`
- **Signing key:** `SysLinuxOS Repository Signing Key <fconidi@gmail.com>`
  (fingerprint `15FF 1461 FF03 E670 01C8  AE8C 5FAD CAF4 5BC3 FA1D`)

## Installation (client side)

Quick method:

```bash
curl -fsSL https://fconidi.github.io/SysLinuxOS-Tools/client/install-repo.sh | sudo bash
```

Or manually:

```bash
# key
curl -fsSL https://fconidi.github.io/SysLinuxOS-Tools/syslinuxos-archive-keyring.asc \
  | sudo gpg --dearmor -o /usr/share/keyrings/syslinuxos-archive-keyring.gpg

# apt source (deb822)
sudo tee /etc/apt/sources.list.d/syslinuxos-tools.sources >/dev/null <<'EOF'
Types: deb
URIs: https://fconidi.github.io/SysLinuxOS-Tools
Suites: tirreno
Components: main
Architectures: amd64
Signed-By: /usr/share/keyrings/syslinuxos-archive-keyring.gpg
EOF

sudo apt update
```

## Packages

| Package | Description |
|---|---|
| [`ethtool-gui`](https://github.com/fconidi/ethtool-GUI) | Inspect and configure Ethernet interfaces with link safeguards and diagnostics |
| [`dhcp-gui`](https://github.com/fconidi/Dhcp-GUI) | Configure and control a Kea DHCPv4 server with safe apply and lease overview |
| [`tftpd-gui`](https://github.com/fconidi/Tftpd-GUI) | TFTP server and client, temporary DHCP server and syslog collector |
| [`syslinuxos-conky-system-four`](https://github.com/fconidi/syslinuxos-conky-system-four) | Transparent system-monitor panel docked on the right side of the desktop (formerly `syslinuxos-conky-window`, kept as transitional package) |
| [`syslinuxos-conky-system`](https://github.com/fconidi/syslinuxos-conky-system) | Transparent tree-style system monitor with automatic display scaling |
| [`syslinuxos-conky-system-two`](https://github.com/fconidi/syslinuxos-conky-system-two) | Transparent monitor with distribution logo, digital clock and six blue and white sections |
| [`syslinuxos-conky-system-three`](https://github.com/fconidi/syslinuxos-conky-system-three) | Transparent monitor with distribution logo, digital clock and cyan rings (formerly `syslinuxos-system-three`, kept as transitional package) |
| [`syslinuxos-conky-system-five`](https://github.com/fconidi/syslinuxos-conky-system-five) | Transparent monitor with blue rings for CPU, RAM, swap, disk and network |
| `syslinuxos-conky-menu` | Shared System Tools > Conky submenu for Conky themes |
| [`distroclone`](https://github.com/fconidi/distroClone) | Universal Live ISO Builder |
| [`distroclone-backup`](https://github.com/fconidi/distroClone-backup) | Snapper backup for distroClone |
| [`distroflash`](https://github.com/fconidi/DistroFlash) | Create Linux and Windows bootable USB media |
| [`distromove`](https://github.com/fconidi/DistroMove) | Migrate an installed Linux system to a new partition with boot setup and checks |
| [`distroclone-usb`](https://github.com/fconidi/distroClone-usb) | Persistent live USB creator with a shared folder and optional encryption |
| [`file-collector`](https://github.com/fconidi/file-collector) | Gather files scattered across many subfolders into one destination |
| `grub-btrfs` | Btrfs snapshots in the GRUB menu (SysLinuxOS build) |
| [`librepods`](https://github.com/librepods-org/librepods) | AirPods control application for Linux |
| [`landiscovery`](https://github.com/fconidi/landiscovery) | Discover local hosts, services and inferred network paths with scan history and comparison |
| [`syslinuxos-boot`](https://github.com/fconidi/syslinuxos-boot) | Graphical GRUB menu settings and Plymouth splash configuration for installed SysLinuxOS systems |
| `syslinuxos-boot-repair` | Graphical GRUB boot repair from a SysLinuxOS Live session |
| `syslinuxos-branding` | SysLinuxOS identity and artwork: version files, GRUB name, desktop and Plymouth themes |
| [`syslinuxos-care`](https://github.com/fconidi/syslinuxos-care) | Desktop system monitoring, cleanup and maintenance |
| [`syslinuxos-anonimo`](https://github.com/fconidi/syslinuxos-anonimo) | Routes all TCP and DNS traffic through Tor with one click (own nftables table and Tor instance) |
| `syslinuxos-job-scheduler` | Graphical editor for user and system cron jobs |
| `syslinuxos-samba-config` | Graphical management of Samba users, shares and service |
| `syslinuxos-service-manager` | Graphical management of system and user services and startup |
| [`syslinuxos-conky-ring`](https://github.com/fconidi/syslinuxos-conky-ring) | Ring-style Conky theme with auto-scaling |
| [`syslinuxos-wifi-analyzer`](https://github.com/fconidi/syslinuxos-wifi-analyzer) | WiFi access point discovery, signal tracking and audible proximity feedback |
| `syslinuxos-snapshots` | Btrfs snapshots and rollback: snapper, snapshots in the GRUB menu and the `syslinuxos-rollback` helper (distributed only through this repository) |
| [`syslinuxos-network-diagnostics`](https://github.com/fconidi/syslinuxos-network-diagnostics) | Guided network diagnostics: system resolver, default route, resolver comparison, TCP and TLS with a redacted report |
| [`syslinuxos-network-neighbors`](https://github.com/fconidi/syslinuxos-network-neighbors) | Show the switch, port and VLAN ID directly connected to each interface using LLDP |
| [`vlanmanager`](https://github.com/fconidi/VlanManager) | Create and manage 802.1Q VLANs on wired interfaces through NetworkManager |
| [`ssh-easygui`](https://github.com/fconidi/ssh-easygui) | Named SSH connections with per-host keys and pinned host keys (also: `ssh-easygui-desktop` GTK front-end, `ssh-easygui-receive` for inbound access) |
| [`syslinuxos-nvidia-setup`](https://github.com/fconidi/syslinuxos-nvidia-setup) | NVIDIA driver setup with optional CUDA for SysLinuxOS 13 and Debian 13 amd64 |
| [`terminal-router`](https://github.com/fconidi/terminal-router) | tmux session recorder for AI-assisted router work |
| [`terminal-system`](https://github.com/fconidi/terminal-system) | AI-assisted two-panel terminal (natural language -> shell commands) |

Wifi Analyzer guides: [English](https://syslinuxos.com/syslinuxos-wifi-analyzer-installation-usage-guide/) | [Italiano](https://francoconidi.it/syslinuxos-wifi-analyzer-guida-installazione-utilizzo/).

Anonimo guides: [English](https://syslinuxos.com/syslinuxos-anonimo-installation-usage-guide/) | [Italiano](https://francoconidi.it/syslinuxos-anonimo-guida-installazione-utilizzo/).

> **Note on `grub-btrfs`**: it is an override of the Debian version. To prevent
> a Debian update (numerically higher version) from replacing it,
> `install-repo.sh` installs a pin in `/etc/apt/preferences.d/99-syslinuxos-tools.pref`
> (`Pin: release o=SysLinuxOS`, `Pin-Priority: 1001`) that always forces the
> SysLinuxOS build. Only `grub-btrfs` is pinned; the other packages keep normal
> priority. Reference file: `client/syslinuxos-tools.pref`.

## Maintenance (maintainer side)

Managed with **reprepro** (automatic signing with the key above):

```
conf/distributions   repo configuration + SignWith
db/                  reprepro internal state
dists/tirreno/       signed indices (InRelease, Release, Release.gpg, Packages)
pool/main/           the .deb files
```

Add/update packages:

```bash
./add-package.sh ../repository/new-package_X.Y_all.deb
git add -A && git commit -m "repo: update packages" && git push
```

reprepro keeps a single version per package: including a newer version replaces
the previous one.

## License

The repository metadata belongs to SysLinuxOS / Franco Conidi (edmond).
Each package keeps its own license.
