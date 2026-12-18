# FleetConsole for Omarchy

Live CPU, RAM and disk meters in the Omarchy bar, from the FleetConsole app.
Click the meters to open the FleetConsole dashboard.

![FleetConsole in the Omarchy bar](preview.png)

## Install

From the Omarchy plugin marketplace, or:

```sh
omarchy plugin add https://github.com/janestreetshiller/fleetconsole-omarchy --enable
```

A few seconds after the widget is added, a small window asks
**"Finish setting up FleetConsole now?"**. Press **Enter**. It downloads the
checksum-verified FleetConsole 1.4.0 app for your machine (x86_64 or
aarch64), starts it as a user service and shows the meters. No password is
needed.

Pressed "No"? Run setup later with:

```sh
bash ~/.config/omarchy/plugins/fleetconsole.bar/install.sh
```

## Usage

- Left click: open the FleetConsole dashboard.
- Right click: open Quick View.
- The meters turn urgent while an agent awaits your answer and dim while the
  fleet controller is offline.

## Dependencies

- Omarchy 4.5 or newer (Hyprland, `omarchy`, `omarchy-shell`, `gum`).
- `curl`, `sha256sum`, `tar`, `systemctl` (all on a stock Omarchy install).
- The FleetConsole app from
  [janestreetshiller/fleet-console releases](https://github.com/janestreetshiller/fleet-console/releases/tag/omarchy-v1.4.0);
  setup installs it under `~/.local`.

## Removal

```sh
bash ~/.local/share/fleet-console/uninstall.sh
```

This stops the service, removes the app and the bar widget. Saved settings
under `~/.local/state/fleetconsole` are kept.

## License

MIT, see [LICENSE](LICENSE).
