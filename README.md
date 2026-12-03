# JackedIN™ — release downloads

JackedIN™ is an SSH, Telnet and serial terminal for network engineers, with a desktop window (GUI), a full command line (CLI) and a local automation API, for Windows, Linux and Raspberry Pi OS (64-bit). There is no macOS build yet.

This repository contains **release binaries and documentation only**. Source code is not published here.

**Try it before you buy it:** every download includes a full-featured 3-day free trial. After the trial, a license key is required. Buy at https://getpathprobe.com/jackedin/ — $19 launch price (regular $29), one-time, with 1 year of updates. **One license = one computer, non-transferable:** the key activates online once and is then locked to that computer.

Support: service@getpathprobe.com

## Download

Get the latest version from the [Releases page](https://github.com/getpathprobe/jackedin-releases/releases/latest).

| Platform | File |
|---|---|
| Windows 10/11 x64 installer | `JackedIN_1.4.0_x64-setup.exe` (per-user, no admin rights needed) |
| Windows 10/11 x64 program files | `jackedin.exe`, `jackedin.com`, `jackedin.integrity` (keep together) |
| Debian/Ubuntu x86_64 | `JackedIN_1.4.0_amd64.deb` |
| Linux x86_64 AppImage | `JackedIN_1.4.0_amd64.AppImage` |
| Raspberry Pi OS 64-bit (arm64) | `JackedIN_1.4.0_arm64.deb` |
| Raspberry Pi OS 64-bit AppImage | `JackedIN_1.4.0_arm64.AppImage` |
| Python client / Nornir plugin (any OS) | `pip install jackedin nornir-jackedin` (PyPI 1.2.0; wheels on the 1.2.0 release) |

New in 1.4.0: **post-quantum SSH you can see.** JackedIN supports the hybrid post-quantum key exchange `mlkem768x25519-sha256` (ML-KEM, the default in OpenSSH 10) and prefers it whenever the server offers it. A **Post-quantum** badge appears in the status bar and the session window. The new session info view shows the negotiated key exchange, cipher, MAC and host key. ECDH is now a fallback for gear without Curve25519, and older devices that still need legacy algorithms are marked with a **Legacy** badge. The desktop window now shows only the damaged-copy message and Quit for a modified copy, and the new arm64 AppImage starts correctly on Raspberry Pi OS. See `RELEASE_NOTES-1.4.0.md`. There is no MSI package. The Windows portable zip and the Linux portable bundles are not rebuilt for 1.4.0; they remain on the 1.3.1 release.

Verify downloads with `SHA256SUMS`. Since 1.2.3 every program also checks itself against a signed `.integrity` manifest; keep it next to the program. A modified copy says "This copy is damaged or has been modified; re-download from getpathprobe.com."

## Video tutorials
Watch the tutorials on YouTube: https://www.youtube.com/@BeenThere.BuiltThat

## Install

**Windows:** run `JackedIN_1.4.0_x64-setup.exe`. It installs for the current user, so no admin rights are needed. Scripts use `jackedin.com`. The installer is not code-signed, so SmartScreen may say "Windows protected your PC": choose **More info**, then **Run anyway**.

**Ubuntu / Debian:**
```sh
sudo apt install ./JackedIN_1.4.0_amd64.deb
jackedin --version
```

**Raspberry Pi OS 64-bit:**
```sh
sudo apt install ./JackedIN_1.4.0_arm64.deb
jackedin --version
```

**AppImage (Linux x86_64 or Raspberry Pi OS 64-bit):**
```sh
chmod +x JackedIN_1.4.0_arm64.AppImage   # or JackedIN_1.4.0_amd64.AppImage
./JackedIN_1.4.0_arm64.AppImage
```

## Python

The `jackedin` Python client and the `nornir-jackedin` Nornir plugin are on PyPI. They are free and drive the installed JackedIN app (72-hour trial, then a license):

```sh
pip install jackedin
pip install nornir-jackedin
```

The same wheels are also on the 1.2.0 release:

```sh
pip install https://github.com/getpathprobe/jackedin-releases/releases/download/v1.2.0/jackedin-1.2.0-py3-none-any.whl
pip install https://github.com/getpathprobe/jackedin-releases/releases/download/v1.2.0/nornir_jackedin-1.2.0-py3-none-any.whl
```

See `JackedIN-Python-Guide.md`. Examples and CI recipes are in `jackedin-python-examples-1.2.0.zip`.

## License

Proprietary. Use is governed by the End User License Agreement in `EULA.txt`. JackedIN™ is an unregistered trademark. All sales are final, no refunds except where required by law. Our order process is conducted by our online reseller Paddle.com, the Merchant of Record for all our orders.
