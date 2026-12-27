# RobustOS-UbuntuTouch

Ubuntu Touch for the Xiaomi Redmi 4X and Redmi Note 5A Prime: Ubuntu 26.04 with the Lomiri interface on Linux 7.4, without any Android part. RobustOS is the packaging
(build scripts, kernel, installer); inside it is Ubuntu with its own names. It is installed with [RobustBoot](https://github.com/srisurya97/RobustBoot), beside the Android on the phone.

## Version
| | |
|---|---|
| RobustOS-UbuntuTouch | **0.2**, 2026-12-27 ([download](https://github.com/srisurya97/RobustOS-UbuntuTouch/releases/tag/v0.2)); every version: [changelog.txt](changelog.txt) |
| Kernel | Linux 7.4, [RobustBoot-linux](https://github.com/srisurya97/RobustBoot-linux) commit `5b1c3c1421be` |
| Needs | RobustBoot 0.7 or newer |

| On the Redmi 4X (santoni, one phone) | |
|---|---|
| screen, touch, keys, keyboard, all of Lomiri's apps | work; 59 pictures a second while swiping |
| Wi-Fi, graphics, loudspeaker, microphone, battery level, vibration | work |
| cameras | smooth preview, photos in 13 and 5 megapixels; video and focusing not tried |
| browser | works; YouTube smooth up to 480p |
| GPS, with a question for each app | works |
| `apt` | works; our repairs stay |
| Bluetooth | switches on and finds devices; connecting not tried |
| modem | finds the networks around. **A real SIM (calls, messages, mobile data): not tried**, every screen tried with a simulated one |
| headphones, sleep, battery life | not tried |

**Redmi Note 5A Prime (ugg):** in the same zip, **not tried yet**, no cameras.

**Know this first:** adb over the cable gives a root shell to whoever holds the phone. Not for private data.

## Install
RobustBoot: **install**, choose the zip, choose where it goes. It gets a partition and a line in the boot menu of its own. The first start asks for language, Wi-Fi, time zone,
name and a code.

## Parts made by others
| Part | Version in 0.2 | From | Changed by us |
|---|---|---|---|
| [Ubuntu](https://ubuntu.com) | 26.04 LTS, arm64 | `ports.ubuntu.com` | settings, list of packages |
| [Lomiri](https://gitlab.com/ubports/development/core/lomiri) and its apps | 0.6.2 | [`ppa:lomiri/builds`](https://launchpad.net/~lomiri/+archive/ubuntu/builds) | sizes, Terminal's settings |
| [System Settings](https://gitlab.com/ubports/development/core/lomiri-system-settings) | 1.5.0 | the same, built here | two pages switched on |
| [Telephony service](https://gitlab.com/ubports/development/core/lomiri-telephony-service) | 0.6.2 | the same, built here | patch |
| [Location service](https://gitlab.com/ubports/development/core/lomiri-location-service) | 3.4.1, commit 92e228be | source, built here | patch |
| [trust-store](https://gitlab.com/ubports/development/core/trust-store) | 2.0.4, commit 4b57029d | source, built here | patch |
| [morph-browser](https://gitlab.com/ubports/development/core/morph-browser), Qt WebEngine | 1.99.6, 5.15.19 | Lomiri's archive, Ubuntu | settings |
| [Mir](https://github.com/canonical/mir) | 2.28.0 | Lomiri's archive | one instruction |
| [Mesa](https://gitlab.freedesktop.org/mesa/mesa) | 26.2.4 | Ubuntu | two repairs |
| [Plasma Camera](https://invent.kde.org/plasma-mobile/plasma-camera) | 2.1.1 | Ubuntu, built here | patch |
| [libcamera](https://libcamera.org) | 0.7.0 | Ubuntu | two sensors' black level |
| [PipeWire](https://pipewire.org), [WirePlumber](https://gitlab.freedesktop.org/pipewire/wireplumber) | 1.6.2, 0.5.13 | Ubuntu | 16-bit samples, the phones' sound profiles |
| [oFono](https://git.kernel.org/pub/scm/network/ofono/ofono.git) | 2.19 | Lomiri's archive | - |
| [rmtfs](https://github.com/linux-msm/rmtfs), [tqftpserv](https://github.com/linux-msm/tqftpserv) | 1.1.1, 1.1.1 | Ubuntu | only copies of the modem's storage |
| [gpsd](https://gpsd.io), [Marble Maps](https://marble.kde.org) | 3.27.5, 25.12.3 | Ubuntu | - |
| [NetworkManager](https://networkmanager.dev), [BlueZ](https://www.bluez.org) | 1.54.3, 5.85 | Ubuntu | addresses for the radios |
| adbd | from a RobustBoot image | [RobustBoot](https://github.com/srisurya97/RobustBoot) | - |
| firmware for sound, sensors, Wi-Fi, video, graphics, modem | the phone's | Qualcomm, Xiaomi | in the zip, **not in this repository** |

All packages: `packages.list`. Ubuntu's and Lomiri's come in the version of the day of the build; every version in an image is in `<out folder>/packages.txt`. Build container: Ubuntu 26.04.
People and projects: [CREDITS.md](CREDITS.md).

## Folders
| Path | What |
|---|---|
| `build.sh` | builds everything, on your computer; calls the ones below |
| `inside.sh` | in the container: the system, then the boot image |
| `packages.list` | the Ubuntu and Lomiri packages in the system |
| `packages.sh`, `camera.sh` | packages built from source with our patches |
| `patches/` | those patches; each is explained at the top of the script that uses it |
| `fixes.sh` | our versions of packaged files, each with its reason; apt does not replace them |
| `rootfs/` | our own files, at the place they have in the system: services, settings, sound profiles, phones' descriptions |
| `src/` | two small programs for GPS |
| `initramfs/` | the start program: finds the system, reads this phone's calibration |
| `installer/`, `zip.py`, `bootimg.py` | the installer, packing the zip, boot images |
| `tools/` | `firmware.sh`: collect the firmware from a phone; `screenshot.py`: a picture of the screen |
| `site/`, `.github/workflows/` | the web page |
| `docs/` | the documents; `docs/brand/`: logo and watermark |
| `VERSION`, `changelog.txt`, `Dockerfile` | this version, all versions, the build container |

## Documents
| I want to | Read |
|---|---|
| fetch, build, install, repair | [docs/BRINGUP.md](docs/BRINGUP.md) |
| commit, tag, release | [docs/WORKFLOW.md](docs/WORKFLOW.md) |
| understand how it is put together | [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) |
| add an app, a service, a repair | [docs/HOW-TO.md](docs/HOW-TO.md) |
| add a phone | [docs/PORTING.md](docs/PORTING.md) |
| know what went wrong before, and why | [docs/FAULTS.md](docs/FAULTS.md) |
| know what is pending | [docs/TODO.md](docs/TODO.md) |
| make a release's files and texts | [docs/templates/](docs/templates/RELEASE-FILES.md) |

## License
What is written here is under the [GNU General Public License, version 2](LICENSE). The packages in the image keep their own licenses, the firmware its makers' terms.
RobustOS-UbuntuTouch is not made or endorsed by Canonical, UBports or Xiaomi.
