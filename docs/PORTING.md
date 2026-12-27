# Adding a phone

The system itself is the same for every phone. What differs is little, but the kernel must drive the phone first.

| # | Step | Where |
|---|---|---|
| 1 | The kernel starts on it with display, touch, storage | [RobustBoot-linux, PORTING.md](https://github.com/srisurya97/RobustBoot-linux/blob/robustboot-mainline/Documentation/robustboot/PORTING.md); its device tree must be in `Image.gz-dtb` |
| 2 | RobustBoot runs on it | [RobustBoot, PORTING.md](https://github.com/srisurya97/RobustBoot/blob/main/docs/PORTING.md) |
| 3 | The installer accepts it | `installer/update-binary`, the line with `santoni|ugg` |
| 4 | Its description: name, 14 to 20 pixels a grid unit, upright | `rootfs/etc/deviceinfo/devices/<phone>.yaml` |
| 5 | Its sound card: which output has the speaker | `rootfs/usr/share/alsa/ucm2/conf.d/<card>/`, `HiFi.conf` |
| 6 | Its firmware: is it the same as in the zip? Some phones accept only files signed for them | `tools/firmware.sh`; ask a tester before relying on it |
| 7 | Its cameras' black level | `rootfs/usr/share/libcamera/ipa/simple/<sensor>.yaml` |
| 8 | Calibration | nothing to do: read from the phone's own `persist` at every start |

Then try in this order: home screen, touch, Wi-Fi, sound, cameras, Bluetooth, GPS, modem. Write what works into the README, what does not into [TODO.md](TODO.md).
