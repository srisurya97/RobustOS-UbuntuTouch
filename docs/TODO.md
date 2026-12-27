# To do

State: 0.2, 2026-12-27. A finished point is deleted here and gets its line in `changelog.txt`.

## Next version
- [ ] System Settings, About: show the version of RobustOS-UbuntuTouch. It must survive `apt`.

## Waiting for a tester
- [ ] 0.2 on the Redmi 4X whose screen stayed dark with 0.1.
- [ ] The Redmi Note 5A Prime (ugg): everything; does it accept the firmware collected from a Redmi 4X?

## Not tried yet
- [ ] A real SIM: signal, messages, calls with sound, mobile data. Jio has only VoLTE calls, which are missing.
- [ ] Headphones, video recording, connecting Bluetooth devices, sleep, battery life.

## Known faults
- [ ] The back camera does not focus: its motor has no driver entry, and libcamera has no autofocus for this chip.
- [ ] At times a green and purple camera picture ("VFE0 rdi0 overflow" in the log); single pixels with wrong colours.
- [ ] Browser video is decoded by the processor: 720p at 60 pictures a second loses almost half of them.
- [ ] Light, proximity and compass: the kernel has them, `iio-sensor-proxy` does not offer them.
- [ ] Only the location service asks for permission; without AppArmor profiles a harmful program can go around it.

## Before private data can be on it
- [ ] adb gives a root shell to anybody with a cable; `sudo` asks nothing while no password is set.

## For other projects
- [ ] Mesa: report the depth buffer fault with `patches/mesa-freedreno-msaa-depth.patch`.
- [ ] When Lomiri with Mir 2 scaling is packaged (0.6.90): take our scale repair out.
