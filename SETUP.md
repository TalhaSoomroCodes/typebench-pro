# Setup Guide

## Requirements

- 64-bit Windows; Windows 10 and 11 are target test environments.
- Internet access to download the release.
- A physical keyboard is recommended.

## Download and verify

1. Open https://github.com/TalhaSoomroCodes/typebench-pro/releases/tag/v0.1.0-beta.1
2. Download TypeBench_Pro.exe, not TypeBench_Pro_v2.exe.
3. In PowerShell, run the following from the download directory:

```powershell
Get-FileHash -Algorithm SHA256 .\TypeBench_Pro.exe
```

Expected SHA-256:

```
e845ab66e87c31afa97e3edf01960c4cae5a1d446a0918c3aa2100aef90608ea
```

If the hash differs, do not run the file. A matching hash confirms file integrity against the published release, not that the software is safe.

Scan the file with your security software before opening it.

## Launch and first session

1. Open TypeBench_Pro.exe if you trust the file and your security policy permits it.
2. If Windows blocks it or displays a security warning, stop and report the exact message. Do not disable security protections.
3. Select a typing test and complete a session.
4. Check WPM, accuracy and whether results are retained after reopening.
5. Report any problems through GitHub Issues.

## Developer setup

The underlying application has an HTML/CSS/JavaScript version, but source files and a reproducible executable build process are not yet published here.

No npm, Python or packaging commands are required for beta testers.

Developer prerequisites and build commands will be documented after verification.
