# Bring-up: fetch, build, install, repair, continue

Everything needed to build this system on a new computer and go on with it. What to do with a finished change: [WORKFLOW.md](WORKFLOW.md); how the parts fit together:
[ARCHITECTURE.md](ARCHITECTURE.md); what went wrong before: [FAULTS.md](FAULTS.md).

## The build computer
You need an **arm64 computer with Docker**. An Apple Silicon Mac is one: the containers then run natively, with no emulation. An
x86 computer has not been tried for the zip.

**Why containers?** A build needs exact versions of many tools. A container brings them along, leaves the computer as it was and
gives the same result next year.

| Container image | Made by | For |
|---|---|---|
| kernel | two Dockerfiles in RobustBoot, built in this order: `tools/kernel/Dockerfile` as `robustboot-kernel:1` (Debian 13, clang and lld 19), then `families/xiaomi/mi8937/kernel-mainline/Dockerfile` as `robustboot-kernel-mainline:1` (adds Rust) | the kernel |
| `robustos-ubuntutouch:1` | this repository's `Dockerfile`: Ubuntu 26.04, `mmdebstrap`, `e2fsprogs`, Python | the system and the zip; `build.sh` makes it by itself |

**The kernel source belongs in a Docker volume, not in a folder on the Mac.** Linux has files whose names differ only in
upper and lower case, and a Mac's disk normally treats those as the same file. For the same reason the kernel's modules travel as one `mods.tar`.

## Fetch
**Kernel**
```sh
docker volume create rb-mainline
docker run --rm -it -v rb-mainline:/k robustboot-kernel-mainline:1 bash
cd /k && git clone -b robustboot-mainline-7.4 https://github.com/srisurya97/RobustBoot-linux linux-7.4
```
What this kernel has on top of Linux 7.4, newest first: `git log 87b69755c..` (that commit is "Linux 7.4"). The rest is Linus's Linux.

**Ubuntu and Lomiri**: nothing to do. `inside.sh` downloads them while building. The key that signs the Lomiri archive is fetched by its full
fingerprint, so another key would not be accepted.

**Firmware**, once, from a phone that runs this system or is in RobustBoot:
```sh
tools/firmware.sh <adb serial> <firmware folder>
```
| Files | Runs | Taken from |
|---|---|---|
| `adsp.*` | sound and sensors | `modem` partition |
| `wcnss.*` | Wi-Fi and Bluetooth | `modem` partition |
| `venus.*` | video chip | `modem` partition |
| `mba.mbn`, `modem.*`, `modem_pr/` | calls, GPS | `modem` partition |
| `a530_*`, `a506_zap.*` | graphics chip | Android's vendor, or `/usr/lib/firmware/qcom` of this system |

Both are opened read-only. The script never opens `persist`, `modemst` or `fsg`, which hold what belongs to one phone. At the end it writes `SHA256SUMS`.

**Mesa's source** is only needed to look for a fault, not for the build.

## Build the kernel
```sh
cd /k/linux-7.4
tools/testing/santoni/build.sh /k/out-7.4-santoni
```
What the script does:

| Step | Why |
|---|---|
| puts three configurations on top of each other: `santoni_defconfig`, `pmos.config`, `santoni.config` | the base, what a Linux distribution needs, what this phone needs |
| checks that every line of `santoni.config` is still there afterwards ("LOST: ...") | the kernel silently drops an option whose requirement is missing |
| builds the kernel, the modules and the device trees of santoni and ugg | the **device tree** says what is connected where; there is no way to ask a phone for that |
| glues both device trees behind the kernel: `Image.gz-dtb` | this is how the bootloader expects it; it picks the one that fits the phone |
| installs the modules into `mods/` | drivers loaded only when needed |

Then collect three files for the zip in one folder:
```sh
cp /k/out-7.4-santoni/santoni/{Image.gz-dtb,version.txt} <kernel folder>/
tar cf <kernel folder>/mods.tar -C /k/out-7.4-santoni/santoni/mods lib     # "lib", not "."
```
**Trap:** with `.` instead of `lib` the names inside begin with `./lib/`, and the zip build stops with "Not found in archive".

## Build the zip
```sh
./build.sh <kernel folder> <RobustBoot image> <firmware folder> <out folder>
```
The first run takes longer because it downloads everything; later ones took about 2 to 7 minutes here.

**`build.sh`** runs on your computer. It checks the firmware against `SHA256SUMS`, makes the container if needed and starts `inside.sh` in it.

**`inside.sh`** runs in the container:

| # | Step | What and why |
|---|---|---|
| 1 | base | `mmdebstrap` installs Ubuntu into a folder: only what `packages.list` names and what that strictly requires. The result is kept, and made new only when the list changes. |
| 2 | our files | copies `rootfs/` over it: services, settings, sound profiles |
| 3a | `packages.sh` | four packages built from source with our patches, installed and held |
| 3b | `fixes.sh` | our versions of packaged files, registered so that apt respects them |
| 4 | modules, firmware | to `/usr/lib/modules` and `/usr/lib/firmware` |
| 5 | `adbd` | `bootimg.py take` pulls it out of the RobustBoot image |
| 6 | inside the new system | language, the user `phone`, services on and off, settings compiled |
| 7 | `os-release` | the name "RobustOS-UbuntuTouch <version>", which RobustBoot shows |
| 8 | `rootfs.img` | `mke2fs -d` turns the folder into one ext4 file. It has little spare room, because the zip holds files below 4 GiB; RobustBoot grows it to its partition |
| 9 | `boot.img` | `bootimg.py make`: kernel, device trees, `initramfs/init`, busybox and the command line, in Android's boot image format, because the bootloader and RobustBoot read that |
| 10 | the zip | `zip.py` |

Before a build look at the free space: about 15 GB are needed. The result is `<out folder>/RobustOS-UbuntuTouch-<version>.zip`.

## Install
1. A phone with [RobustBoot](https://github.com/srisurya97/RobustBoot) 0.7 or newer, and a backup.
2. The zip to the SD card: `adb push`, or a card reader. Over a weak cable in pieces; compare the sha256 on the phone before installing.
3. RobustBoot: **install**, the zip, "a new system" or "replace" (erases the old one with its files), the size, slide. About 5 minutes.
4. Boot menu: start it. It asks for language, Wi-Fi, time zone, name and a code. Home screen after about 40 seconds.
5. A shell: `adb -s <serial> shell`, as root. Its user is `phone`.

## Try a kernel without writing to the phone
```sh
adb -s <serial> reboot bootloader
fastboot -s <serial> boot boot.img        # "boot", not "flash"
```
The bootloader (it must be unlocked) loads the image into memory and starts it. **The image itself is not written anywhere; the next restart brings
back what was there before.** The system in the partition does run, though, and can write to its own partition.

| Trap | What happens | Way out |
|---|---|---|
| **the partition's name** | `boot.img` says `root=PARTLABEL=robustos`. RobustBoot corrects the name when it installs; over the cable nobody does. If yours is called otherwise, the start finds nothing and restarts, and **the old system comes up and looks like a success**. | change the name in a copy of the image's command line |
| **old system, new kernel** | the new start program expects the firmware in the system. In an older system it was missing: no Wi-Fi, no Bluetooth, wrong clock | bring the firmware along, or install the whole zip |
| **which kernel runs?** | the version text is the same for each build | `cat /proc/version`: compare the number after `#` and the date |

The last row matters most: **after every test start, first prove that the new kernel is the one running.**

## Repair
| What you see | What to do |
|---|---|
| it does not start, or the screen stays dark | hold power, start again: RobustBoot's menu comes. Logs, "save logs" there; the system's own log is in its partition, `/var/log/journal` |
| did the new system start, or the old one? | `cat /proc/version`; `uname -r` says `7.4.0-RobustBoot-mainline` |
| a service failed | `systemctl --failed`, `journalctl -b -u <name>` |
| an app misbehaves | `journalctl -b --user`, as the user `phone` |
| a fix of ours seems gone after an update | `dpkg-divert --list | grep local`, `apt-mark showhold` |
| nothing helps | install the zip again with "replace"; copy the user's files out of `/home/phone` with RobustBoot's Files first |

## Measuring instead of guessing
| Question | Method | Why it can be trusted |
|---|---|---|
| Is sound coming out, and how loud? | play a 1 kHz tone, record it with the phone's own microphone, measure only that frequency | noise in the room hardly counts |
| How many graphics faults? | `/proc/interrupts`: `gpu-irq` (finished jobs) against `arm-smmu-context-fault` | the counter leaves nothing out, unlike the log |
| Is the picture right? | the same page several times, `tools/screenshot.py`, compare with the most frequent picture, count different pixels | one look can miss a fault that comes and goes |
| Which setting matters? | change **one** thing at a time, always beside a run without the change | otherwise you do not know what helped |
| What does the browser do? | start it with `QTWEBENGINE_REMOTE_DEBUGGING=127.0.0.1:9222`, `adb forward tcp:9333 tcp:9222`, then ask it through Chrome's debugging protocol | gives lost video frames and frame rate as numbers |
| Which camera data is lost? | kernel log: `VFE0 rdi0 overflow` | reported by the hardware |
| Is the processor sound? | every core alone, then all together for 45 s; check each result, watch heat and clock | finds wrong results as well as slow ones |

Results of that kind, on santoni:

| Measured | Result |
|---|---|
| YouTube at 360p and 480p | no lost frames while measuring |
| YouTube at 720p, 60 frames per second | almost half of the frames lost |
| processor | no wrong result; at most 74 °C; slows down at about 73 °C |

## How it was made so far
25 December 2026: postmarketOS was the plan, Ubuntu with Lomiri was chosen because its packages are current; home screen, touch, Wi-Fi, sound, cameras the same day. 26 December: smooth
drawing, modem, GPS, location permission, first release (0.1). 27 December: the maker's panel values in the kernel, power button, 0.2.

Claude did the work with the owner at the phone, and always in this order: does something ready exist (an app, a package, a newer version)? What does the log say? One
change at a time, measured against a run without it. Then a fix that survives `apt`: a file of our own first, `dpkg-divert` second, a held package last.

## Glossary
| Word | Meaning |
|---|---|
| adb, fastboot | tools for the cable: adb talks to a running system, fastboot to the bootloader |
| boot image | one file with kernel, start program and command line |
| calibration | values measured at the factory for one single phone |
| command line | text the kernel is given at its start, for example where the system lies |
| device tree | description of what is connected where in a phone |
| dpkg-divert | Debian's way to keep your own version of a packaged file |
| firmware | programs for the chip's other processors (sound, Wi-Fi, video, graphics) |
| freedreno | the open driver for Qualcomm's Adreno graphics, part of Mesa |
| GMEM | the graphics chip's own small memory |
| initramfs | the small start program in the boot image; it finds the real system |
| kexec | one kernel starts the next without going through the bootloader |
| mainline | the kernel as Linus Torvalds publishes it, not a maker's copy |
| Mir, Wayland | the display server inside Lomiri, and the language apps speak with it |
| module | a driver outside the kernel, loaded when needed |
| PARTLABEL | a partition's name |
| persist | the partition with a phone's calibration and addresses; never written here |
| PPA | an extra package archive for Ubuntu |
| QMI, QRTR | the language of Qualcomm's modems, and the way it travels between the processors |
| rootfs | the whole system as one file system |
| UCM | sound profiles: which switches of the sound chip belong to which output |
| VoLTE | calls over LTE; Jio has no others |
| watchdog | a timer that restarts the phone unless it is reset in time |
| zram | swap kept compressed in memory |
