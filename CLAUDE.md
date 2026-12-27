# For Claude

Read [docs/README.md](docs/README.md) (which document is for what), then [docs/WORKFLOW.md](docs/WORKFLOW.md) before changing anything and [docs/TODO.md](docs/TODO.md) for what is pending.
Before a repair: [docs/FAULTS.md](docs/FAULTS.md) and [docs/HOW-TO.md](docs/HOW-TO.md).

- Commit on `main`. Release, tag and publish only when the owner says so, and only a zip that was installed on a phone.
- Never write `modemst1`, `modemst2`, `fsg` or `persist`. Always name the phone with `-s <serial>`; ask before restarting it.
- Repairs survive `apt`. Prefer another app to repairing an unsuitable one. Inside the system Ubuntu's names stay.
- Say what was tried and what was not. Correct a document in the same change that makes it untrue.
- Public repository: no firmware, serial numbers, addresses, positions, Wi-Fi names, logs.
