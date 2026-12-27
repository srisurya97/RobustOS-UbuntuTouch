# How to add or repair something

| I want to | Do |
|---|---|
| add an app from Ubuntu or Lomiri | its package in `packages.list`, then build. Try it first on the phone with `apt install` |
| hide an app nobody needs on a phone | a file of the same name in `rootfs/usr/local/share/applications/` with `NoDisplay=true` |
| change a setting | a file of our own beside the package's: `*.d/phone.conf`, a `.gschema.override`; in `rootfs/` at its place |
| add a service | the program in `rootfs/usr/local/sbin/`, its `.service` in `rootfs/etc/systemd/system/`, and switch it on in `inside.sh`, step 6 |
| change a packaged file | `fixes.sh`: `dpkg-divert` keeps ours when the package is updated. The build stops when the original is no longer the one the repair was made for |
| change a program's source | a patch in `patches/`, built in `packages.sh`; the package is held |
| change a program inside a library | only when nothing else helps: `fixes.sh`, as for Mesa and Mir; the package is held |
| change the kernel | in RobustBoot-linux |

**First ask whether to repair at all.** Another app from the archive that suits this system is better than a repaired one that does not
([FAULTS.md](FAULTS.md), 5: the camera). When a newer package has the repair, ours goes.

**Taking a repair away:** `rm <file>; dpkg-divert --rename --remove <file>`, or `apt-mark unhold <package>`.

After each: does it survive `apt install --reinstall <package>` and a restart?
