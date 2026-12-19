# Installing

The image is flashed over USB with the panel in Rockchip **Loader** mode. Flashing erases the
panel. The per-device data in Rockchip's vendor storage (Wi-Fi/Bluetooth MAC, serial number) is
not touched.

## What you need

- The panel open, with USB data and the **Loader** pad (marked UBOOT) reachable.
- A computer with Rockchip's tools:
  - Linux: `rkdeveloptool` (backup and restore) and `upgrade_tool` (flashing `update.img`, free
    from Rockchip's [rkbin repository](https://github.com/rockchip-linux/rkbin/blob/master/tools/upgrade_tool))
  - Windows: `RKDevTool` and Rockchip's `DriverAssistant`
- The image zip from the [releases](../../../releases), unzipped.

## 1. Enter Loader mode

U-Boot enters download mode when it sees the Loader key held at reset. On the NSPanel Pro 120
that key is the **Loader** pad (marked UBOOT): pulled to ground, it reads as a pressed button.

1. Connect the panel's USB to the computer.
2. Hold the Loader pad to ground and power the panel on (or reset it with the NRST pad). Keep the
   pad grounded for about two more seconds.
3. `rkdeveloptool ld` now lists a *Loader* device (USB `2207:330d`).

Pad photos: [Loader and Maskrom](https://robolegion.com/sonoff-nspanel-pro-120-loader-and-maskrom-mode-2/).

## 2. Back up Sonoff's firmware

Make a complete image of the eMMC before anything else, and keep it safe. It is the only way back
to the stock firmware.

Loader mode can only read the first 32 MB (everything beyond comes back as `0xCC` bytes), so the
backup is read in **Maskrom** mode with the loader from
[`tools/loader-noreadlimit`](../tools/loader-noreadlimit). Loader mode can send the panel there:

```sh
sudo rkdeveloptool rd 3                                    # Loader -> Maskrom
sudo rkdeveloptool ld                                      # now lists a Maskrom device
sudo rkdeveloptool db tools/loader-noreadlimit/rk3326_loader_v2.12.140-noreadlimit.bin
sudo rkdeveloptool rl 0 15269888 nspanel-stock-full.img    # 7.8 GB, about 15 min
sudo rkdeveloptool rd                                      # restart
```

If `db` reports a failure, run it again: the first try sometimes comes a moment too early. If
`rd 3` does not bring up Maskrom, ground the **D0** pad at reset instead.

Then enter Loader mode again as in step 1.

## 3. Flash

Linux:

```sh
unzip nspanel-deb13-20261212-1797106129-update.img.zip
sudo ./upgrade_tool uf nspanel-deb13-20261212-1797106129-update.img
```

Windows: in `RKDevTool` open *Upgrade Firmware*, choose *Firmware* → the `.img`, then *Upgrade*.

The tool writes all partitions and restarts the panel. It boots straight into Phosh, with no login
screen.

## 4. First start

1. Connect to Wi-Fi from the Quick Settings (swipe down from the top).
2. Open a terminal and change the password: `passwd` (user and password are both `robolegion`).
   SSH accepts password logins only after this.
3. Optional: *Zigbee Radio* for the radio, *Panel Sensors* for brightness and wake settings.

## Going back to stock

Enter Loader mode as in step 1, switch to Maskrom with `rkdeveloptool rd 3`, then write the backup
back:

```sh
sudo rkdeveloptool db tools/loader-noreadlimit/rk3326_loader_v2.12.140-noreadlimit.bin
sudo rkdeveloptool wl 0 nspanel-stock-full.img
sudo rkdeveloptool rd
```

## If the panel does not boot

Hold the Loader pad at reset as in step 1 and flash the image again. If even Loader mode does not
come up, **Maskrom** mode (the **D0** pad grounded at reset) is built into the chip and always
answers.
