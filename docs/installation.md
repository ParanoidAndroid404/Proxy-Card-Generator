# Installation

## What you need

- Windows 10 or Windows 11, 64-bit.
- About 100 MB of disk space for the program.
- Nothing else: Python and every library the program uses are inside the download.

Tested on Windows 10 (version 22H2). On Windows 11, installing, the built-in self-test, opening the window and uninstalling were checked on a clean ARM machine; the full test run has only been done on Windows 10.

## Install with the Setup file

1. Open the [latest release](https://github.com/ParanoidAndroid404/Proxy-Card-Generator/releases/latest).
2. Under **Assets**, download `Proxy-Card-Generator-v<version>-Windows-x64-Setup.exe` (about 37 MB).
3. Run it. It installs for your Windows account only and does not ask for administrator rights.
4. Windows may show **"Windows protected your PC"**. This appears because the program is not
   code-signed. Choose **More info**, then **Run anyway**.
5. Choose whether you want a desktop shortcut, then **Install**. The program starts when setup finishes.

To update later, download the newer Setup file and run it over the old version. Your projects and
settings are kept.

## Portable copy

1. Download `Proxy-Card-Generator-v<version>-Windows-x64-Portable.zip` (about 44 MB).
2. Unzip it anywhere, for example to a folder on your desktop or a USB stick.
3. Run `ProxyCardGenerator.exe` in the unzipped folder.

The portable copy does not add Start menu entries or file associations. Your settings are still
stored in your Windows account (see [Where things are kept](user-guide.md#where-things-are-kept)).

## Check your download

Each release has a `SHA256SUMS.txt` file listing the SHA-256 checksum of the Setup file and the
portable zip. To check a download, open PowerShell in your Downloads folder and run:

```powershell
Get-FileHash .\Proxy-Card-Generator-v<version>-Windows-x64-Setup.exe -Algorithm SHA256
```

The long value it prints must match the line for that file in `SHA256SUMS.txt` (capital and small
letters do not matter). If it does not match, delete the file and download it again from this
repository's Releases page.

## Uninstall

**Windows Settings › Apps › Installed apps › Proxy Card Generator › Uninstall.** For the portable
copy, delete the unzipped folder.

Uninstalling removes the program only. Your projects in *Documents\Proxy Card Generator* and your
settings in *%LOCALAPPDATA%\ProxyCardGenerator* stay; delete those folders yourself if you want
everything gone.

## If Windows or your antivirus blocks it

- **SmartScreen** ("Windows protected your PC"): expected for an unsigned program. More info › Run anyway.
- **Antivirus warning:** programs packaged the way this one is are sometimes flagged by mistake.
  First [check your download](#check-your-download). If the checksum matches and your antivirus
  still objects, please [open an installation issue](https://github.com/ParanoidAndroid404/Proxy-Card-Generator/issues/new/choose)
  naming the antivirus product and the detection name.

More help: [troubleshooting](troubleshooting.md).
