# How RobustOS-UbuntuTouch is put together

There is no Android part in this system: no Halium, no libhybris, no Android kernel or service. Lomiri is the interface of Ubuntu Touch; here it runs on an ordinary
Ubuntu, as it would on a laptop.

## The layers
| Layer | What it is here |
|---|---|
| boot menu | RobustBoot starts `boot.img` (kernel + a small start program) from its menu |
| start program | `initramfs/init`: finds the system's partition, reads this phone's calibration, hands over to systemd |
| system | Ubuntu 26.04 for arm64, from Ubuntu's archive |
| interface | Lomiri, from the Lomiri team's archive `ppa:lomiri/builds` |
| graphics | Mesa's freedreno driver for the Adreno 505, Mir as the display server inside Lomiri |
| sound, camera | PipeWire with WirePlumber; libcamera for the cameras |
| network | NetworkManager, wpa_supplicant |

## Why this way
A phone sold with Android has drivers in two halves: one in the maker's old kernel, one in closed Android libraries ("vendor"). Neither
works without the other. That leaves two ways to bring another system to it:

| Way | How | Price |
|---|---|---|
| with an Android layer (Halium, libhybris) | keep the maker's kernel and Android's drivers, run Linux beside them | bound to that old kernel and those libraries |
| **without one: this project** | a current kernel (Linux 7.4) with open drivers; above it an ordinary Linux | every part of the phone needs an open driver first |

The second way was possible because the kernel already drove the phone's screen, touch, graphics, sound, Wi-Fi and cameras. Then the phone is, for
the system above, just a small arm64 computer, and **Ubuntu can be installed as on a laptop**, from ordinary packages.

**Why Lomiri:** it is made for touch and is the interface of Ubuntu Touch. **Why Ubuntu 26.04:** the Lomiri team builds current
packages for it. postmarketOS was the first plan; it was dropped when the package archives were compared.

One consequence runs through this whole story: Lomiri grew up on phones *with* an Android layer. Where it expects a service from there, something is
missing here. The camera and the power button are examples.

## The parts, and where they come from
| Part | Source | What we changed |
|---|---|---|
| kernel | [RobustBoot-linux](https://github.com/srisurya97/RobustBoot-linux): Linus's v7.4 + the work of [msm89x7-mainline](https://github.com/msm89x7-mainline/linux) + ours | drivers, device trees, configuration; all in that repository |
| base system | Ubuntu 26.04 ("resolute") for arm64, `ports.ubuntu.com` | the list of packages, settings |
| Lomiri, its apps, the browser (morph-browser) | the Lomiri team's archive [`ppa:lomiri/builds`](https://launchpad.net/~lomiri/+archive/ubuntu/builds) | two settings pages of the Terminal |
| graphics library | [Mesa](https://gitlab.freedesktop.org/mesa/mesa) 26.2.4, Ubuntu's package; driver "freedreno" for the Adreno 505 | two faults corrected in the library |
| cameras | [libcamera](https://libcamera.org) 0.7 (Ubuntu) and [Plasma Camera](https://invent.kde.org/plasma-mobile/plasma-camera) 2.1.1 (Ubuntu) | black level of both sensors, a start entry, the app built with our patch |
| permission question, location, settings, phone service | [trust-store](https://gitlab.com/ubports/development/core/trust-store) and [lomiri-location-service](https://gitlab.com/ubports/development/core/lomiri-location-service) at fixed commits; settings and phone service from the Lomiri team's archive | one patch each, see `packages.sh` |
| SIM, calls, messages | [oFono](https://git.kernel.org/pub/scm/network/ofono/ofono.git) 2.19 (Lomiri team's archive), `rmtfs`, `tqftpserv` (Ubuntu) | their services, see [FAULTS.md](FAULTS.md) 9 |
| sound | PipeWire and WirePlumber (Ubuntu) | sound profiles for both phones, 16-bit samples |
| firmware: small programs for the chip's own processors | the phone itself, collected once by `tools/firmware.sh` | nothing |
| calibration: measured at the factory, different in every phone | the `persist` partition of the phone it runs on, at every start | nothing, and it is only read |
| `adbd` (developer's cable) | taken out of a RobustBoot image | nothing |
| boot menu and installer | [RobustBoot](https://github.com/srisurya97/RobustBoot) 0.7 or newer | - |

**Firmware and calibration are not the same thing.** Firmware is identical on every phone of the model, so it can be in the zip.
Calibration and addresses belong to a single phone and are never shipped.

**The firmware is not in this repository** and not under its license: it belongs to Qualcomm and Xiaomi. It is in the released zip.

## From source to a running phone
```
 RobustBoot-linux          a phone with its        packages.list,         Ubuntu's archive,
 (kernel source)           Android, once           rootfs/, fixes.sh      ppa:lomiri/builds
       │                         │                  (this repository)            │
 tools/testing/            tools/firmware.sh              │                      │
 santoni/build.sh                │                        │                      │
       │                         │                        │                      │
 Image.gz-dtb, modules     firmware folder                │                      │
       └────────────┬────────────┴────────────────────────┴──────────────────────┘
                    ▼
             build.sh ──► inside.sh  (in a container)
                    │
          ┌─────────┴──────────┐
     rootfs.img             boot.img
     (the system, ext4)     (kernel + start program)
          └─────────┬──────────┘
                 zip.py
                    ▼
       RobustOS-UbuntuTouch-<v>.zip ──► RobustBoot: Install ──► partition + menu entry
                                                               │
                            home screen ◄── systemd ◄── init ◄─┘ start
```

## What is in the zip

| File | For |
|---|---|
| `META-INF/com/google/android/update-binary` | the installer, a shell script; `zip.py` writes the size and checksum of the system into it |
| `os-release` | the name, readable without unpacking the system |
| `boot.img` | kernel and start program |
| `rootfs.img` | the system; 3.9 GB unpacked; the whole zip is 1.28 GB |

## What happens in a start
```
RobustBoot's menu
  │  loads boot.img and jumps into the new kernel (kexec); boot and recovery are not written
  ▼
Linux 7.4      reads the device tree, starts the built-in drivers
  ▼
initramfs/init   1. finds the system's partition: root=PARTLABEL=<name> on the command line
  │              2. opens persist READ-ONLY, copies the Wi-Fi and sensor calibration and the Bluetooth address into memory
  │              3. tells the kernel where the calibration lies
  ▼
systemd        loads the other drivers; they fetch their firmware from /usr/lib/firmware
  │            our services: watchdogs, adb-usb, screen-keys, bt-address
  ▼
LightDM        signs in the user "phone"
  ▼
Lomiri         reads /etc/deviceinfo: a phone, upright, 14 pixels per grid unit ──► home screen
```
**Two watchdogs** run all the time: the processor's (30 s) and the power chip's (60 s). `watchdogs` feeds both every 5 s. If the phone
hangs, nobody feeds them, and it restarts by itself instead of staying dead.

How the jump from one kernel to the next works is in RobustBoot's
[BOOT-MENU.md](https://github.com/srisurya97/RobustBoot/blob/main/docs/design/BOOT-MENU.md).

## How RobustBoot installs the zip
1. RobustBoot sees `rootfs.img` in the zip: "this is a Linux". It shows the name from `os-release`.
2. It makes **one partition** and an entry in the boot menu.
3. It points the names `by-name/robustos` and `by-name/boot` at that partition and at a file of the menu entry. The installer believes it is writing
   the phone's boot partition; **in truth it writes a file**. Partitions the phone needs are locked in the kernel meanwhile.
4. The installer checks the phone's model and the partition's size, writes the system, **reads it back and compares checksums**, then writes `boot.img`.
5. RobustBoot puts the partition's real name into `root=PARTLABEL=` and `/etc/fstab` and grows the file system to fill the partition.

Installing over an older RobustOS-UbuntuTouch erases everything in it. Android on the phone stays.

## What apt may change, and what it may not
`apt` updates Ubuntu's and Lomiri's packages as on any Ubuntu. What was made for this phone stays as it is:

| Ours | Why apt leaves it alone |
|---|---|
| kernel, modules, firmware, sound profiles | no package owns these files; a new kernel comes with a new zip |
| services and settings (`rootfs/`) | the same |
| Mesa (`mesa-libgallium`) | held at this version (`apt-mark hold`), because every version brings its own file; until Mesa has the correction |
| Mir's graphics part (`mir-platform-graphics-gbm-kms23`) | held as well: the fix belongs to exactly this version |
| our versions of packaged files (`fixes.sh`) | `dpkg-divert`: apt puts the package's version beside ours, as `<file>.distrib` |

`dpkg-divert --list | grep local` shows the last kind on the phone. When a package's new version repairs the fault itself, the line in `fixes.sh` can go.
