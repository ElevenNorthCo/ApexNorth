## What’s new in v0.5.2

- Apex North now recognizes complete laps at SUGO International Racing Course and shows the track outline in Activity.
- Restored desktop build and packaging for the bundled Kokoro race engineer. The voice model and voice choices are unchanged.
- Updated the Mac desktop build hosts while keeping support for both Intel and Apple Silicon.

## Install

Website: **[apexnorth.app](https://apexnorth.app)**

| Computer | Download |
|---|---|
| Mac with Apple Silicon (M1 or newer) | **ApexNorth-macOS-AppleSilicon.dmg** |
| Mac with an Intel chip | **ApexNorth-macOS-Intel.dmg** |
| Windows 10 / 11 | **ApexNorth-Windows-Setup.exe** |
| Linux | **ApexNorth-Linux.AppImage** or **.deb** |
| Android (ARM64) | **ApexNorth-Android.apk** |

Or install from the terminal (see the README's *Install* section):

- macOS / Linux: `curl -fsSL https://raw.githubusercontent.com/ElevenNorthCo/ApexNorth/main/install.sh | bash`
- Windows (PowerShell): `irm https://raw.githubusercontent.com/ElevenNorthCo/ApexNorth/main/install.ps1 | iex`

The race engineer's voice is built in. Nothing else to install.

**Already on 0.3.0 or newer?** Click **Update** in the app's top bar (or **Settings → Version & updates**). It downloads, installs and restarts by itself.

**First launch on a Mac (downloaded in the browser):** macOS will say it can't check the app. Open **System Settings → Privacy & Security**, scroll down and click **Open Anyway**. The terminal install skips this.

**First launch on Windows (downloaded in the browser):** if SmartScreen appears, click **More info → Run anyway**. When Windows Firewall asks, allow ApexNorth on private networks so it can hear your PlayStation.
