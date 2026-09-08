<p align="center">
  <img src="icons/netbird-connected.svg" width="80" alt="NetBird Status icon" />
</p>

<h1 align="center">NetBird Status</h1>

<p align="center">
  Unofficial GNOME Shell panel indicator for <a href="https://netbird.io">NetBird</a>.<br>
  Not affiliated with NetBird GmbH.
</p>

<p align="center">
  <a href="https://github.com/iiAku/gnome-shell-extension-netbird/actions/workflows/ci.yml"><img src="https://github.com/iiAku/gnome-shell-extension-netbird/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <img src="https://img.shields.io/badge/GNOME_Shell-46--50-blue" alt="GNOME Shell 46-50">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green" alt="MIT License"></a>
</p>

> [!WARNING]
> ## ⚠️ Deprecated — use the official NetBird desktop app
>
> **This extension is no longer maintained. There will be no further releases.**
>
> NetBird shipped a Linux systray as far back as [v0.6.0](https://github.com/netbirdio/netbird/releases/tag/v0.6.0) (May 2022), but it was a minimal Fyne tray menu — which is why this extension existed.
> That gap closed with [**NetBird v0.75.0**](https://github.com/netbirdio/netbird/releases/tag/v0.75.0) (23 July 2026), a complete rewrite of the desktop client as a Wails v3 app with a **new system tray using per-platform, theme-aware icons**, a real connection view, exit-node switcher, peers and networks browser, profile management, full settings and debug-bundle creation.
>
> The official client now does everything this extension did, and much more. **Use it instead:**
>
> - [NetBird desktop app overview](https://docs.netbird.io/client/desktop-app)
> - [Linux installation guide](https://docs.netbird.io/get-started/install/linux)
>
> ### GNOME users: one extra step
>
> The official tray uses the D-Bus **StatusNotifierItem** protocol, which GNOME does not implement natively. Install and enable the AppIndicator support extension:
>
> ```bash
> # Fedora / RHEL
> sudo dnf install gnome-shell-extension-appindicator
> # Debian / Ubuntu
> sudo apt install gnome-shell-extension-appindicator
>
> gnome-extensions enable appindicatorsupport@rgcjonas.gmail.com
> ```
>
> Then restart GNOME Shell (`Alt+F2` > `r` > Enter on X11) or log out and back in on Wayland.
>
> ### Caveats worth knowing
>
> The `netbird-ui` desktop app needs **GTK 4.10+ and WebKitGTK 6.0** (Ubuntu 24.04+, Debian 13+, Fedora 43+, RHEL/AlmaLinux/Rocky 10+ with EPEL) and is packaged for **x86_64 only**. On older distributions or on arm64, use the `netbird` CLI. Since [v0.76.2](https://github.com/netbirdio/netbird/releases/tag/v0.76.2) a legacy GTK3 UI package is also available for distros without WebKitGTK 6.0.
>
> This repository stays online for reference. Existing installs keep working, but they will not receive updates.


---

A lightweight panel indicator that lets you monitor and control your NetBird VPN connection directly from the GNOME Shell top bar.

<p align="center">
  <img src="screenshots/connected.png" height="280" alt="Connected state" />
  &nbsp;&nbsp;
  <img src="screenshots/disconnected.png" height="280" alt="Disconnected state" />
  &nbsp;&nbsp;
  <img src="screenshots/preferences.png" height="280" alt="Preferences window" />
</p>

## Features

- Bird icon in the top panel with color-coded connection state
- One-click connect and disconnect
- Automatic browser SSO — detects the login URL from `netbird up` and opens it
- Self-hosted support — works with custom management URLs (Zitadel, Keycloak, etc.)
- Feature flags toggled live — Allow SSH, Rosenpass, Lazy Connections, Block Inbound reconnect transparently without manual cycling
- Instant status detection via sysfs inotify on WireGuard interface changes
- Error reports written to the systemd journal with full context (versions, OS, session type, stack trace)
- Debug bundle generation from the menu
- Written in TypeScript, bundled with Bun, zero runtime dependencies

## Requirements

- GNOME Shell 46 or newer
- `netbird` CLI installed and the daemon running (`systemctl status netbird`)
- Your user must be able to run `netbird status` without `sudo` (NetBird daemon socket permissions)

## Install (deprecated)

> Please install the [official NetBird desktop app](https://docs.netbird.io/get-started/install/linux) instead. The instructions below remain only for people already running this extension or building it from source.

### Uninstall

```bash
gnome-extensions disable netbird-status@iiaku
gnome-extensions uninstall netbird-status@iiaku
```

### From zip

Download the latest `.shell-extension.zip` from [Releases](https://github.com/iiAku/gnome-shell-extension-netbird/releases), then:

```bash
gnome-extensions install "netbird-status@iiaku.shell-extension.zip"
gnome-extensions enable netbird-status@iiaku
```

Log out and back in (Wayland) or press `Alt+F2` > `r` > Enter (X11) to activate.

### From source

Requires [Bun](https://bun.sh), `glib-compile-schemas`, `jq`, and `zip`.

```bash
git clone https://github.com/iiAku/gnome-shell-extension-netbird.git
cd gnome-shell-extension-netbird
bun install
make install
make enable
```

Log out and back in (Wayland) or press `Alt+F2` > `r` > Enter (X11) to activate.

## Configuration

Click the bird icon > **Settings** for quick toggles, or open **Advanced Settings** for the full preferences window.

You can also run:

```bash
gnome-extensions prefs netbird-status@iiaku
```

| Setting | Default | Description |
|---|---|---|
| NetBird URL | `https://api.netbird.io:443` | Management and admin URL for `netbird up` |
| Daemon address | `unix:///var/run/netbird.sock` | Path to the NetBird daemon socket |
| Poll interval | `60s` | Background status refresh frequency (3-300s) |
| Connect on startup | Off | Automatically run `netbird up` when the extension loads |
| Allow SSH | Off | Pass `--allow-server-ssh` to `netbird up` |
| Quantum-Resistance | Off | Pass `--enable-rosenpass` (experimental) |
| Lazy Connections | Off | Pass `--enable-lazy-connection` (experimental) |
| Block Inbound | Off | Pass `--block-inbound` to `netbird up` |

Toggling any feature flag while connected triggers an automatic reconnect so the change takes effect immediately.

## Troubleshooting

### No icon in the panel

Run `make logs` while toggling the extension in Extension Manager. Most failures are missing imports or an uncompiled gschema:

```bash
make schemas && make install
```

### "netbird CLI not found"

Ensure the `netbird` binary is on your PATH and the daemon is running:

```bash
which netbird
systemctl status netbird
```

### Permission denied

Verify `netbird status` works as your user without `sudo`. If not, check socket permissions:

```bash
ls -l /var/run/netbird.sock
```

### SSO browser never opens

Run `netbird up` directly from a terminal. The extension parses the first `http://` or `https://` URL from stdout/stderr. If your identity provider embeds the URL differently, this extension cannot help — it is unmaintained. Use the [official NetBird desktop app](https://docs.netbird.io/client/desktop-app).

### Reporting errors

When an error occurs, the extension logs a detailed report to the systemd journal — extension version, daemon version, GNOME Shell version, OS, session type, and stack trace. Read it with:

```bash
journalctl -f -o cat /usr/bin/gnome-shell
```

Issues on this repository are no longer monitored. For problems with the official client, use the [NetBird issue tracker](https://github.com/netbirdio/netbird/issues).

## Development

See [CONTRIBUTING.md](CONTRIBUTING.md) for the full development guide.

**Quick start:**

```bash
bun install        # install deps + register git hooks
bun run build      # bundle extension + prefs
bun test           # run unit tests
make install       # build + install to GNOME Shell
make logs          # tail extension logs
```

### Architecture

```
src/
  extension.ts              Entry point — enable/disable lifecycle
  prefs.ts                  Adw preferences window
  lib/
    indicator.ts            PanelMenu.Button, state machine, polling
    netbird-client.ts       Gio.Subprocess wrapper around the netbird CLI
    netbird-args.ts         Pure argv builder for netbird commands
    netbird-status-parser.ts   Parses `netbird status` text output
    netbird-version-parser.ts  Parses `netbird version` output
    netbird-errors.ts       Typed error hierarchy
    error-report.ts         GitHub-issue-ready error formatter
    netbird-state.ts        State enum (Connected, Disconnected, etc.)
    settings.ts             GSettings key constants
    constants.ts            CLI flags, timeouts, UI labels
```

## License

[MIT](LICENSE) — see the license file for details.

The NetBird bird mark is a trademark of NetBird GmbH. This project is not affiliated with or endorsed by NetBird GmbH.
