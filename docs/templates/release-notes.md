# RobustOS-UbuntuTouch <VERSION>

Ubuntu Touch (Ubuntu 26.04 LTS, Lomiri) on Linux 7.4 for the Xiaomi Redmi 4X, packed for RobustBoot. It gets a partition and a line in the boot menu of its own; the Android on the phone stays.
**Back up what you need first.** The bootloader must be unlocked.

| Phone | State |
|---|---|
| Redmi 4X (santoni) | installed from this zip and started on <n> phone(s) |
| Redmi Note 5A Prime / Y1 (ugg) | <state>; no cameras |

**New in <VERSION>**
- <what a user notices, one line each; "not confirmed yet" where it is>

**Install:** RobustBoot **0.7** or newer. Copy the zip to the SD card, Install, choose it, choose where it goes. The first start asks for language, Wi-Fi, name and a lock code.
**Coming from <OLD>:** choose "replace". It **erases** the old system with its files and settings; copy what you need first.

**Works on the Redmi 4X:** <list>
**Not tried or not finished:** <list>

**Know this first:** adb over the cable gives a root shell to whoever holds the phone, and sudo asks no password. Not for a phone with private data.

**The makers' firmware** (sound, sensors, Wi-Fi, video, graphics) in the zip belongs to Qualcomm and Xiaomi and is not under this project's license.

Source, build and how it works: github.com/srisurya97/RobustOS-UbuntuTouch, tag `v<VERSION>`; the kernel: github.com/srisurya97/RobustBoot-linux, commit `<COMMIT>`
Credits: UBports and Lomiri, Ubuntu, the msm8937 mainline developers, and the projects named in the README

sha256 <SHA256>
