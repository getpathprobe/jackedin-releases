# JackedIN™ — release downloads

JackedIN™ is an SSH, Telnet and serial terminal for network engineers, with a desktop window (GUI), a full command line (CLI) and a local automation API, for Windows, Linux and Raspberry Pi OS (64-bit). There is no macOS build yet.

This repository contains **release binaries and documentation only**. Source code is not published here.

**Try it before you buy it:** every download includes a full-featured 3-day free trial. After the trial, a license key is required. Buy at https://getpathprobe.com/jackedin/ — $19 launch price (regular $29), one-time, with 1 year of updates. **One license = one computer, non-transferable:** the key activates online once and is then locked to that computer.

Support: service@getpathprobe.com

Follow: [X @BTBTchannel](https://x.com/BTBTchannel) · [YouTube: Been There, Built That](https://www.youtube.com/@BeenThere.BuiltThat)

## Download

Get the latest version from the [Releases page](https://github.com/getpathprobe/jackedin-releases/releases/latest).

| Platform | File |
|---|---|
| Windows 10/11 x64 installer | `JackedIN_1.4.1_x64-setup.exe` (per-user, no admin rights needed) |
| Debian/Ubuntu x86_64 | `JackedIN_1.4.1_amd64.deb` |
| Linux x86_64 AppImage | `JackedIN_1.4.1_amd64.AppImage` |
| Linux x86_64 portable zip | `jackedin_1.4.1_linux_x64.zip` (`jackedin`, `jackedin-cli`, `jackedin.integrity`, guide, EULA) |
| Raspberry Pi OS 64-bit (arm64) | `JackedIN_1.4.1_arm64.deb` |
| Raspberry Pi OS 64-bit AppImage | `JackedIN_1.4.1_arm64.AppImage` |
| Python client / Nornir plugin (any OS) | `pip install jackedin nornir-jackedin` (PyPI 1.2.0; wheels on the 1.2.0 release) |

New in 1.4.1: **runs on older Linux again.** The Linux packages need only glibc 2.34 or newer, so Ubuntu 22.04, Debian 12, Raspberry Pi OS Bookworm and Linux Mint 21 can run them (1.3.0 to 1.4.0 needed glibc 2.39). **Generate key pair** and `jackedin keygen` now default to ECDSA P-384, following OpenSSH's development tree; Ed25519 is still a choice and an existing key file is never overwritten. `jackedin exec` now recognizes a Junos prompt followed by a `{master:N}` role line. Every package includes the EULA at `LICENSE/EULA.txt`, and the Windows installer removes leftover files from older versions on install and uninstall. See `RELEASE_NOTES-1.4.1.md`. There is no MSI package and no Windows portable zip. 1.4.0 added post-quantum SSH session info (ML-KEM badge), an ECDH fallback and a Legacy badge; see `RELEASE_NOTES-1.4.0.md`.

Verify downloads with `SHA256SUMS`. Since 1.2.3 every program also checks itself against a signed `.integrity` manifest; keep it next to the program. A modified copy says "This copy is damaged or has been modified; re-download from getpathprobe.com."

## Video tutorials
Watch the tutorials on YouTube: https://www.youtube.com/@BeenThere.BuiltThat

## Install

**Windows:** run `JackedIN_1.4.1_x64-setup.exe`. It installs for the current user, so no admin rights are needed. Scripts use `jackedin.com`. The installer is not code-signed, so SmartScreen may say "Windows protected your PC": choose **More info**, then **Run anyway**.

**Ubuntu / Debian:**
```sh
sudo apt install ./JackedIN_1.4.1_amd64.deb
jackedin --version
```

**Raspberry Pi OS 64-bit:**
```sh
sudo apt install ./JackedIN_1.4.1_arm64.deb
jackedin --version
```

**AppImage (Linux x86_64 or Raspberry Pi OS 64-bit):**
```sh
chmod +x JackedIN_1.4.1_arm64.AppImage   # or JackedIN_1.4.1_amd64.AppImage
./JackedIN_1.4.1_arm64.AppImage
```

**Portable zip (Linux x86_64):**
```sh
unzip jackedin_1.4.1_linux_x64.zip
cd jackedin-portable
./jackedin --version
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
