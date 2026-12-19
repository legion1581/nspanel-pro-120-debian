# Debian 13 for the Sonoff NSPanel Pro 120

![Debian 13 on the Sonoff NSPanel Pro 120](docs/images/hero.jpg)

Debian 13 (trixie) on a Linux 6.1 kernel for the **Sonoff NSPanel Pro 120**: a touch desktop in
portrait, the Zigbee radio, the light and proximity sensors, and the Mali GPU with OpenGL ES and
Vulkan. One image, flashed once over USB.

| | |
|---|---|
| Device | Sonoff NSPanel Pro 120 (portrait 750×1334) |
| SoC | Rockchip RK3326-S, 4× Cortex-A35 @ 1.5 GHz, Mali-G31 |
| Memory | 2 GB LPDDR4X @ **1056 MHz** (Sonoff stock: 786), 8 GB eMMC |
| Radio | EFR32MG21 Zigbee / Thread |
| System | Debian 13 (trixie) arm64, Linux 6.1 |

> [!WARNING]
> Installing replaces Sonoff's firmware and erases the panel. Make a full backup first
> ([docs/INSTALL.md](docs/INSTALL.md)). Only for the **NSPanel Pro 120**: other NSPanel models use
> different hardware.

## What works

<p align="center"><img src="docs/images/phosh.gif" width="320" alt="Phosh: home screen, Quick Settings, app search and a terminal"></p>

- **Desktops:** Phosh in portrait by default (on-screen keyboard, gestures), plus GNOME, Xfce and
  Weston. `nspanel-desktop` lists them and switches between them.
- **GPU:** Mali-G31 with OpenGL ES 3.2 and Vulkan 1.3, on Wayland and X11.
- **Zigbee:** the *Zigbee Radio* app shows the radio, joins or leaves a network, flashes radio
  firmware (Zigbee router, NCP (EZSP), Multi-PAN RCP, OpenThread RCP, Zigbee + Thread, or Sonoff's
  stock NCP) and runs a TCP bridge for Home Assistant ZHA / Zigbee2MQTT (`socket://<panel>:6638`).
  Phosh shows a Zigbee icon in the status bar and a Quick Settings tile.
- **Sensors:** the *Panel Sensors* app: auto-brightness, wake on approach, wake on tap. On Phosh the
  same settings are also in *Mobile Settings → NSPanel*.
- **Wi-Fi, Bluetooth and the speaker.**
- **Browser:** Chromium with hardware H.264 decoding, set up to ask YouTube for H.264 (the RK3326
  has no VP9 or AV1 decoder).
- **USB:** adb, plus a network link where the panel is `192.168.77.1`.
- **Memory** pinned at 1056 MHz, the top of Rockchip's validated range for the RK3326-S.

## Install

Flash `update.img` over USB with the panel in Rockchip **Loader** mode. See
[docs/INSTALL.md](docs/INSTALL.md): backup, flashing, first login, and the way back to stock.

## First login

| | |
|---|---|
| User | `robolegion` |
| Password | `robolegion` |
| Root | locked, use `sudo` |

Change the password first (`passwd`). Until you do, **SSH refuses password logins**.

```sh
ssh robolegion@<panel-ip>        # over Wi-Fi
ssh robolegion@192.168.77.1      # over the USB cable
```

## Desktops

```sh
nspanel-desktop                  # list them, * marks the default
sudo nspanel-desktop xfce --now  # switch now; without --now at the next boot
```

| Desktop | Best for |
|---|---|
| **Phosh** | fingers: on-screen keyboard, gestures, portrait |
| **Weston** | a kiosk or a dashboard: the lightest |
| **GNOME** | the full desktop, landscape |
| **Xfce** | classic X11 apps |

## Updates

The image is a snapshot. `sudo apt update && sudo apt upgrade` updates Debian's own packages like on
any Debian. Rockchip's patched packages (GPU driver, Weston, mutter, the X server) are **held**, so an
upgrade never replaces them. Don't `dist-upgrade` to a newer Debian release. New images, if any, are
published as [releases](../../releases).

## Known limitations

- `adb shell` over USB is a **root shell with no password**: the recovery hatch. It needs the
  cable, but keep it in mind.
- Memory speed stays pinned at 1056 MHz: switching speeds at run time hung the panel.
- No VP9 or AV1 hardware decoding; video plays fast only as H.264.
- GNOME and Xfce expect a mouse; Phosh and Weston suit a finger.

## Going back to stock

Enter Loader mode, switch to Maskrom and write your backup back. See
[docs/INSTALL.md](docs/INSTALL.md#going-back-to-stock).

## More

The whole story is on [robolegion.com](https://robolegion.com/tag/sonoff/): kernel, display, touch,
Wi-Fi, sound, sensors, Zigbee, Vulkan vs OpenGL ES, desktops, and the
[Debian 13 image](https://robolegion.com/sonoff-nspanel-pro-120-debian-13-image/) itself.

## Credits

Made by [RoboLegion](https://robolegion.com). Built on Rockchip's Linux SDK, Debian, Phosh and
Silicon Labs' Simplicity SDK.

## Licenses

The firmware image is a bundle of software from many projects, each under its own license:

| Component | License |
|---|---|
| Debian 13 packages | each package's own license (mostly GPL, LGPL, MIT, BSD) |
| Linux kernel 6.1, U-Boot | GPL-2.0 |
| Phosh, GNOME, Xfce, Weston | GPL / LGPL / MIT |
| Chromium | BSD-3-Clause and others |
| Rockchip boot loaders, DDR init, BL31/OP-TEE, Mali GPU driver | Rockchip, binary only |
| Zigbee/Thread radio firmware | Silicon Labs SDK license (the stock NCP image is Sonoff's) |

RoboLegion's own parts (the panel apps, scripts, tools and docs in this repo) are under the
[MIT License](LICENSE).
