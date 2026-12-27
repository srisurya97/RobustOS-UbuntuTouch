# Every fault, how its cause was found, and what was done

In the order they came, on a Redmi 4X. Read this before repairing something similar; where a fix of ours lies in the system is in the last column.

| Seen | How it was searched | Cause | Fix | Where |
|---|---|---|---|---|
| the picture blinked | system log: one program crashed again and again and took Lomiri down with it | the on-screen keyboard is a Qt 6 program; Qt 6's Wayland part was missing | `qt6-wayland` | `packages.list` |
| no keyboard in text fields | the keyboard ran, but nobody called it | Lomiri is a Qt 5 program; only the Qt 6 side of the connection was installed | `maliit-inputcontext-qt5`, `-gtk3` | `packages.list` |
| Wi-Fi "connected", without internet | looked at the interface itself: it was not connected | the driver finds no address for the radio | one made from the serial number, the same at every start | `wlan-address`, a udev rule |
| no sound | played a tone and recorded it with the phone's microphone | nothing managed the sound devices, and nothing described the speaker's path through the chip | WirePlumber and sound profiles | `rootfs/usr/share/alsa/ucm2` |
| home screen 34 s late | compared "system ready" (16 s) with "Lomiri starts" (50 s), looked at what ran in between | trim and apt jobs loaded the storage | they run 20 minutes after the start | `*.timer.d/phone.conf` |
| Music app silent | the player started and got stuck | Qt 5's media part was missing | `libqt5multimedia5-plugins`, GStreamer | `packages.list` |
| camera app: "cannot access camera", later a sideways, squeezed picture | followed which service the app asks | the app is made for Android's camera service | another app instead of repairing this one, see below | `packages.list` |
| Lomiri ended when the camera switched | kernel log: out of memory | a 3840x2160 preview, no swap; the kernel ended the largest program, Lomiri | compressed swap in memory (zram); apps are ended before Lomiri | `zram-generator.conf`, `oom.conf`, `60-zram.conf` |
| no Bluetooth offered | asked the kernel through its management interface: a radio exists, "unconfigured" | after its start the radio has no address | the phone's own address, from `persist` | `bt-address` |
| power button without effect | the key reached the system; read what the power service `repowerd` waits for | on Ubuntu Touch `lomiri-system-compositor` tells it about keys; Ubuntu does not have that program | a small service with the same D-Bus names | `screen-keys` |
| browser hangs | attached a debugger to the hanging program: always inside Mesa's `calc_nbins` | see 1 | two instructions in Mesa | `fixes.sh`, `patches/` |
| sound very low | the same tone in 16 and 24 bit, heard with the microphone: 47 dB apart | see 2 | 16-bit samples | `60-sound-16-bit.conf` |
| camera pictures upside down | photographed with both cameras while the acceleration sensor said "upright" | both angles in the device tree were half a turn off | the right angles | kernel, `msm8940-xiaomi-santoni.dts` |
| camera app ends when the camera is switched | debugger: a failed assertion in libcamera's `processStats` | the kernel never told when a picture begins, so libcamera had no exposure noted for some of the first ones | the driver sends that event | kernel, `camss-vfe-gen1.c` |
| camera laggy, the whole phone slow with it | the kernel's swap thread at 83 % | the preview ran at the sensor's full size, 50 MB a picture | a small preview, full size only for a photo | `patches/plasma-camera.patch`, `camera.sh`; kernel, `s5k2xx.c` |
| the speaker hisses all the time | the list of what is switched on (`dapm` in debugfs): the amplifier was on with nothing playing | the device tree named a switch inside the sound chip, `HPHR`, instead of its output `HPH_R` | the right names, ugg too | kernel, both `.dts` files |
| Lomiri jerky, also with every clock at its highest | see 8 | it waited instead of working | one instruction in Mir | `fixes.sh` |
| apps draw three times too many pixels | Lomiri's log: a window 1238 high, its picture 2167 | the screen's scale was given to the apps a second time | scale 1; the shell's own sizes set apart | `lomiri-scale`, `fixes.sh` |
| Bluetooth missing after some starts | the service's log: it had crashed | the kernel sends short messages in between; the program expected 8 bytes and got 6 | such messages are skipped | `bt-address` |
| graphics faults in the kernel log | see 3 | our kernel sent a needless command after every job | not sent any more. Released | kernel: `a5xx_gpu.c` |
| small icons with wrong blocks | see 4 | a value in Mesa that is right only for a bigger chip | the right values for the Adreno 505 | `fixes.sh` |
| YouTube's icons with black blocks, still there after 4 | see 7 | the browser's engine draws small curves wrong when it draws pages on the graphics chip | pages are drawn on the processor | `/etc/environment.d/60-browser.conf` |
| Terminal's settings cut off | looked at the window's width | it was wider than the screen | the width of a phone | `fixes.sh` |
| a press of the power button while the system starts switches the phone off | a tester's log | `systemd-logind` acts on the button until Lomiri takes it over | logind leaves it alone; eight presses during a start | `logind.conf.d/phone.conf` |
| the zip could not be installed: unpacking stopped or hung | read the zip's header | a new Python writes "size elsewhere" (ZIP64) for files over 2 GiB; the unzip of recoveries does not know that | the size is written into the header | `zip.py` |

## 1 The browser that hung
A graphics chip like this one draws in **tiles**: the picture is cut into pieces that fit into its own small, fast memory (136 KiB here, 1 MiB in the
biggest of the family). Mesa works out how large a tile may be.

For smooth edges a page is drawn with 4 samples per pixel. Mesa counted those samples **twice** for the depth buffer: 4 bytes × 4 × 4 = 64 bytes per pixel
instead of 16. Then not even the smallest tile fits, and the search for one that does never ends. On chips with more memory it does fit, which is probably why nobody
noticed. The patch for Mesa itself is in `patches/`; it has not been sent to its authors yet.

## 2 The sound that was 47 dB too low
First suspicion: the amplifier. Its registers were compared with the maker's values: equal. Second: the volume. A filter that made it louder
helped, but it only covered the fault up. Then came the test that decided it:

| Played | Microphone heard |
|---|---|
| tone at -20 dB, 16-bit | -38.6 dB |
| the same tone, 24-bit | -85.3 dB |

8 bits are 48 dB. So 24-bit samples are read 8 bits too low somewhere between the kernel's driver and the sound processor. PipeWire had chosen 24 bits because
the driver offers them. Today PipeWire is told to use 16. The proper repair, in the kernel's driver, is still open.

## 3 One graphics fault for every job
The kernel log was full of `gpu fault ... iova=0 dir=WRITE`: something wrote to address 0. The way to the cause:

1. The browser was suspected, but the faults also came without it.
2. Counting lines in the log misled: always exactly 10 per test. **The log limits how often it repeats a message.**
3. The interrupt counters do not lie: **12,473 finished jobs, 12,473 faults.** One each, so it could not depend on what was drawn. It had to be
   something the kernel adds to every job.
4. In `a5xx_submit()` every job ends with "you may switch to another queue now, and write a note to address 0", where 0 is meant to say "no note".

Newer firmware skips the note; the result says that this phone's firmware does write it. With a single queue there is nothing to switch to, so the
command is now sent only when there is more than one. After the change: **8,630 jobs, 0 faults.**

## 4 The icons with wrong blocks
A test page with 240 small icons, loaded 8 times per setting, compared pixel by pixel:

| Setting | Wrong pixels per load |
|---|---|
| normal | 491, all 8 times |
| without the chip's own memory (`FD_MESA_DEBUG=nogmem`) | 0 |
| after the fix | 0, all 8 times |

So the fault was in the use of the chip's memory. One register (`RB_CCU_CNTL`) says where in it the caches lie. Mesa 26.2.4 gives **all chips of the family the same
number**, the right one for the Adreno 530 with 1 MiB and 4 cores. Newer Mesa has it per chip, and the same formula gives our values:

| | Mesa 26.2.4 | Adreno 505 |
|---|---|---|
| drawing in tiles | `0x7c13c080` | `0x7f03f000` |
| drawing directly | `0x10000000` | `0x04000000` |

## 5 The camera, and when not to repair
Lomiri's camera app was brought to life step by step, and each repair showed the next fault. The reason lay deeper: it expects Android's camera service.
So all those repairs were thrown away and apps made for libcamera were tried:

| App | Result |
|---|---|
| Lomiri's | needs Android's camera service |
| GNOME's (Snapshot) | clean picture, but limited to 1080p in its own code |
| **Plasma Camera** | full size, 13 and 5 megapixels |

Plasma Camera is not made for Lomiri, which shrinks such windows. A start entry of ours sets its scale to 1.17, the largest at which it still fits the
screen, and enlarges the font. **The lesson: ask first whether the program suits the system, then repair.**

A colour correction was tried as well and taken out again, because it turned bright spots pink with libcamera 0.7.

## 6 Keeping apt from undoing it
Changing a packaged file is easy; the next `apt upgrade` would simply overwrite it. `dpkg-divert` is Debian's own way around that: it notes "this file is
ours", and apt then puts the package's version beside it, as `<file>.distrib`. `fixes.sh` does this and **stops the build when the original file has changed**,
so a fix never lands blindly on a new version. Mesa is held at its version as well, because its file name contains it.
More: [ARCHITECTURE.md](ARCHITECTURE.md#what-apt-may-change-and-what-it-may-not).

## 7 The icons the browser itself drew wrong
YouTube's share arrow and mute sign still had black blocks after 4. Eight settings of Mesa and of the browser changed nothing; drawing the pages on the
processor (`--disable-gpu-rasterization`) made them right. The blocks ran row by row from a point to the icon's right edge, as if "inside" and "outside" had been mixed
up. The engine's code for small curves counts exactly that, on the processor; that the mistake is there is **likely, not proven**.

| Pages drawn on | Icons | Scrolling, frames per second |
|---|---|---|
| graphics chip | wrong | 41.5 |
| processor | right | 40.8 |

So the way around costs nothing you could see. Putting the finished pieces of a page together still happens on the graphics chip.

## 8 Smoothness: when a faster chip does not help
Swiping through Lomiri showed 33 pictures a second instead of 60. The usual suspects were tried first, with the same swipes made by a script each time:

| Tried | Result |
|---|---|
| no blur | nothing beyond the usual variation |
| apps kept on the fast processor cores | nothing |
| graphics chip and processor always at full clock | 39 pictures a second: still not smooth |

The last line was the clue: if full speed does not help, speed is not what is missing. So the time of a picture was measured part by part: the processor
needed about 9 ms, the graphics chip about 9 ms, and there are 16.7 ms for a picture. Each alone is fast enough. **One after the other they need 18 ms**, and a
picture that is late by one millisecond waits for the screen's next turn.

They worked one after the other because of Mir, which shows Lomiri's pictures: with one screen it waits until a picture is visible before the next may be begun.
Its source says why: less delay, on a computer that is fast enough. With two screens Mir does not wait. One instruction less, and one screen is treated the same way:
**52 pictures a second at normal clock**. The price is a delay of up to one picture, 17 ms, between the finger and the screen.

The rest came from memory. A small helper that needs 0.1 MB had 8 MB: Ubuntu's C library asks for memory in blocks of 2 MB for every program. Without them
(`/etc/tmpfiles.d/memory-blocks.conf`) **670 MB are in use after the start instead of 1200**, and swiping reaches 59 pictures a second, the screen's limit.

The browser gained from all of this: a test page scrolls at 59 pictures a second, 41 before. Two settings of its own matter as well: pages are laid out for a
screen 360 wide, like on other phones (`zoomFactor=2`), and "desktop site" stays off. With it on, YouTube sends its version for computers: the browser needed
1021 MB instead of 484, and a video had not started after 38 seconds; the phone version had played 31 seconds by then without losing a picture.

## 9 The modem, without risk for the phone's identity
The modem is a computer of its own with its own storage: two partitions (`modemst1`, `modemst2`) and a backup (`fsg`) that hold the IMEI and the radio's
calibration. It reads and writes them through a program on our side, `rmtfs`. Ubuntu's package lets it write the real partitions. If that goes
wrong, the phone has lost its identity. So `modem.service` copies them into memory at every start, and `rmtfs` only ever sees the copies (Ubuntu's own service is
masked). Checksums of the partitions before and after days of use are the same.

```
modem (own processor) ── QMI messages over QRTR ──► oFono ──► telepathy ──► phone, messages, SIM pages
        │  its storage: copies in memory
        └─ location service ──► qmi-gps ──► gpsd ──► gps-relay ──► Lomiri's location service ──► apps
```
oFono wants channels for data that the kernel makes only on request, and removes those it finds: `modem-channels` makes them after its start.

**Testing without a SIM:** `ofono-phonesim` (in Ubuntu) plays a modem with a SIM and a caller. With it every page can be opened, a message goes out and
comes in, and the phone rings. It cannot show the real signal or whether one hears the other.

## 10 GPS: four small faults in a row
| Seen | Cause | Answer |
|---|---|---|
| Lomiri expects Android's GPS driver | made for phones with Android's lower half | `qmi-gps` starts the modem's receiver and hands out its text lines; `gpsd` understands those |
| no position 15 minutes after a start | the location service connects to gpsd once; gpsd drops who is silent for 15 minutes | `gps-relay` stands between: one side stays open for good |
| positions get older and older | it reads one report in 1.2 s, several come per second | the relay passes on the newest only |
| no position again after location was off and on, or after the last app had closed | the service forgets how many apps are waiting and counts below zero | `patches/lomiri-location-service.patch` |

## 11 The question "may this app know your location?"
Ubuntu builds the location service without this question: every app gets the position. The program that asks, trust-store, is not in Ubuntu 26.04; the
two pages in System Settings are commented out in its package. All three are built here (`packages.sh`). What the original expects and this system does not have:

| Expected | Here | Answer |
|---|---|---|
| AppArmor in the kernel names the app that asks | not in our kernel, and Debian packages bring no profile | Lomiri starts each app in a systemd unit named after it: `/proc/<pid>/cgroup` tells |
| an app names its icon by a full path | `Icon=marble` | looked up among the system's icons |
| the user has a folder for apps of their own | not there, and the lookup gave up | it may be missing |

A switch "off" while a map was open stopped the whole service for good: it waited for itself. The newest source has the repair, so that one is built.

## 12 The answered call without a screen
In two of three tries an answered call ran on, but nothing was on the screen to end it with. The log: "Available channel was not approved". Two programs
work together: one rings and answers, the other holds the running call and refuses calls nobody has answered. The order came about by chance: when the
call was handed over before the news "answered" had arrived, it was refused. Now it waits up to two seconds for that news. Such a fault is called a **race**.
