# JackedIN™ 1.4.0 — What's new

JackedIN 1.4.0 is for Windows 10/11, Linux x86_64 (Debian/Ubuntu) and Raspberry Pi OS 64-bit (arm64). Trial and license terms are unchanged. You get a 72-hour trial. After that, one license covers one computer, cannot be transferred and includes one year of updates. Your existing license keeps working after the upgrade.

## Post-quantum SSH, and you can see it
- **Hybrid post-quantum key exchange.** JackedIN supports `mlkem768x25519-sha256`. This combines ML-KEM-768 with X25519 and is the default key exchange in OpenSSH 10.
  - JackedIN prefers it whenever the server offers it.
  - Against an OpenSSH 10 server, JackedIN negotiates `mlkem768x25519-sha256`.
  - Because it is a hybrid, the session is still protected by X25519 as well as ML-KEM.
- **Post-quantum badge.** When a session uses the hybrid post-quantum key exchange, the status bar and the session window show a **Post-quantum** badge.
- **Session info.** The status bar shows the key exchange of the current SSH session. Hover over it to see the cipher, MAC and host key. Click the badge to open the **SSH session** window ("Negotiated algorithms for this session"). The CLI writes the same four values to its session log.
- **ECDH fallback.** If a server offers neither post-quantum nor Curve25519 key exchange, JackedIN can fall back to ECDH (`ecdh-sha2-nistp256` and the other NIST curves). Many older network devices offer only ECDH. Servers that offer Curve25519 still get `curve25519-sha256`, as before.
- **Legacy badge for older gear.** Older switches and routers may offer only old algorithms such as `diffie-hellman-group14-sha1`. JackedIN still connects to them, and it marks the session with a **Legacy** badge so you know the link uses old crypto. `--no-legacy-ssh` turns the old algorithms off.

Which key exchange you get depends on what the server offers. JackedIN uses the hybrid post-quantum exchange when it is available and tells you plainly when it is not.

## Other fixes
- **Damaged-copy message in the desktop window.** If a program file has been modified, the window shows only "This copy is damaged or has been modified; re-download from getpathprobe.com." and a **Quit** button. It no longer shows a license entry field. The command line refuses a modified copy the same way.
- **arm64 AppImage.** New AppImage downloads for Raspberry Pi OS 64-bit and Linux x86_64. The AppImages use your system's C library instead of bundling one. This makes the arm64 AppImage start correctly on a Raspberry Pi.

## Downloads
- **Windows:** `JackedIN_1.4.0_x64-setup.exe` installs per user, so no admin rights are needed.
  - The installer is not code-signed, so SmartScreen may say "Windows protected your PC". Choose **More info**, then **Run anyway**.
  - The installed program files are also attached as `jackedin.exe`, `jackedin.com` and `jackedin.integrity`. Keep the three together.
  - There is no MSI package in this release.
- **Linux x86_64:** `JackedIN_1.4.0_amd64.deb` or `JackedIN_1.4.0_amd64.AppImage`.
- **Raspberry Pi OS 64-bit (arm64):** `JackedIN_1.4.0_arm64.deb` or `JackedIN_1.4.0_arm64.AppImage`.

The Windows portable zip and the Linux portable bundles and standalone binaries are not rebuilt for 1.4.0. For those, use 1.3.1, or the AppImage on Linux.

## Tested before release
Each build passed a live license check:
- online activation, then offline use
- refusal on a second computer
- a fresh 72-hour trial
- an upgrade from 1.3.x that kept the existing license
- refusal of a tampered copy

The test licenses were then revoked. Post-quantum, Curve25519, ECDH and Legacy sessions were checked against OpenSSH 10 and OpenSSH 9.6 servers, including servers limited to ECDH or legacy key exchange.

Every program checks itself against its signed `.integrity` manifest, so a modified copy is refused. Verify downloads with `SHA256SUMS`.

Copyright © 2026 JackedIN. All rights reserved.
