# JackedIN™ 1.4.1 — What's new

JackedIN 1.4.1 is for Windows 10/11, Linux x86_64 (Debian/Ubuntu) and Raspberry Pi OS 64-bit (arm64). Trial and license terms are unchanged. You get a 72-hour trial. After that, one license covers one computer, cannot be transferred and includes one year of updates. Your existing license keeps working after the upgrade.

## Runs on older Linux again
- **glibc 2.34 floor.** JackedIN 1.3.0 to 1.4.0 needed glibc 2.39, so Ubuntu 22.04, Debian 12, Raspberry Pi OS Bookworm and Linux Mint 21 could not run them. The 1.4.1 Linux packages are built on Ubuntu 22.04 and need only glibc 2.34 or newer (the `.deb` declares `libc6 (>= 2.34)`). The build now fails if a shipped program needs a newer glibc.

## New SSH keys default to ECDSA P-384
- **Generate key pair** and `jackedin keygen` now write an ECDSA P-384 key to `~/.ssh/id_ecdsa` (or `id_ecdsa_jackedin` when that file already exists). This follows OpenSSH's development tree, which changed `ssh-keygen`'s default to P-384.
- Ed25519 is still a choice: pick it in the dialog, or run `jackedin keygen --type ed25519`.
- An existing key file is never overwritten. Ed25519 and RSA logins still work.
- Legacy mode for older Cisco IOS and Junos is unchanged, and `--no-legacy-ssh` still turns only the old algorithms off.

## Fixes
- **Juniper exec.** `jackedin exec` now recognizes a Junos prompt when a `{master:N}` role line comes before or after `user@host>`, the same way `connect` already did. Before, the command could wait until it timed out. Cisco `host>` and `host#` prompts are unchanged.
- **EULA in every package.** The Windows install, the `.deb` and AppImage packages and the Linux x64 zip all include the end-user license at `LICENSE/EULA.txt`. The user's guide install section now matches these packages.
- **Cleaner Windows install and uninstall.** The Windows installer removes a leftover `EULA.txt` and two old Ansible `.pyc` files from earlier versions, on install and on uninstall. Your license and app data are left in place. The Windows program now carries JackedIN version and publisher details.

## Downloads
- **Windows:** `JackedIN_1.4.1_x64-setup.exe` installs per user, so no admin rights are needed.
  - The installer is not code-signed, so SmartScreen may say "Windows protected your PC". Choose **More info**, then **Run anyway**.
- **Linux x86_64:** `JackedIN_1.4.1_amd64.deb`, `JackedIN_1.4.1_amd64.AppImage`, or the portable `jackedin_1.4.1_linux_x64.zip`.
- **Raspberry Pi OS 64-bit (arm64):** `JackedIN_1.4.1_arm64.deb` or `JackedIN_1.4.1_arm64.AppImage`.

There is no MSI package and no Windows portable zip in this release.

## Tested before release
Before release, JackedIN 1.4.1 passed a live license check on two Windows computers, an Ubuntu laptop, an Ubuntu VM and a Raspberry Pi:
- a first-time install with no earlier app data
- a fresh 72-hour trial
- online activation of a live license
- refusal on a second computer
- refusal of a tampered copy
- a clean uninstall

The test licenses were then revoked.

Every program checks itself against its signed `.integrity` manifest, so a modified copy is refused. Verify downloads with `SHA256SUMS`.

Copyright © 2026 JackedIN. All rights reserved.
