# JackedIN™ 1.4.2 — What's new

JackedIN 1.4.2 is for Windows 10/11, Linux x86_64 (Debian/Ubuntu) and Raspberry Pi OS 64-bit (arm64). Trial and license terms are unchanged. You get a 72-hour trial. After that, one license covers one computer, cannot be transferred and includes one year of updates. Your existing license keeps working after the upgrade.

## Post-quantum TLS for license activation
- **Hybrid key exchange.** JackedIN's outbound HTTPS, including license activation, now offers the post-quantum hybrid group **X25519MLKEM768** first and falls back to plain X25519 when a server does not support it. Activation works either way, so nothing changes for you.
- Before release, a live license activation was confirmed to negotiate X25519MLKEM768.

## Serial console login fix
- **No keystrokes on its own.** A scripted serial `connect` no longer presses Enter by itself. An idle console may already be sitting at `Username:`, `Password:` or `login:`, and an extra Enter could be taken as an empty login attempt.
- A silent port now exits with a hint instead of sending anything. Pass `--wake` only when sending Enter is safe. In a terminal the session stays open so you can type; a script names the prompt it found and exits.

## Stronger tamper detection
- A modified program is refused before `license status` can succeed. The integrity check now covers every byte of the file that was executed, and a fresh trial no longer turns that failure into a successful exit.

## Downloads
- **Windows:** `JackedIN_1.4.2_x64-setup.exe` installs per user, so no admin rights are needed.
  - The installer is not code-signed, so SmartScreen may say "Windows protected your PC". Choose **More info**, then **Run anyway**.
- **Linux x86_64:** `JackedIN_1.4.2_amd64.deb`, `JackedIN_1.4.2_amd64.AppImage`, or the portable `jackedin_1.4.2_linux_x64.zip`.
- **Raspberry Pi OS 64-bit (arm64):** `JackedIN_1.4.2_arm64.deb` or `JackedIN_1.4.2_arm64.AppImage`.

There is no MSI package and no Windows portable zip in this release.

## Tested before release
Before release, JackedIN 1.4.2 passed a live license check on a Windows computer, an Ubuntu laptop and a Raspberry Pi:
- online activation of a live license
- a check of the file hashes, signatures and version
- refusal of a tampered copy

The test licenses were then revoked. The same code had passed a full first-time-user, trial, upgrade, one-computer-limit and uninstall pass as a release candidate, and only the version number, guide and changelog were changed for this release build.

Every program checks itself against its signed `.integrity` manifest, so a modified copy is refused. Verify downloads with `SHA256SUMS`.

Copyright © 2026 JackedIN. All rights reserved.
