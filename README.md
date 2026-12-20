# Corely for Windows

Review Windows protection, find files that take up space and manage startup apps in one place.

[![Download the latest public Corely release for Windows x64](https://img.shields.io/github/v/release/skeira97/super-hardening-releases?label=Download%20Corely&style=for-the-badge&color=0078D4)](https://github.com/skeira97/super-hardening-releases/releases/latest/download/CorelySetup.exe)

[Release notes](https://github.com/skeira97/super-hardening-releases/releases/latest) · [SHA-256 checksum](https://github.com/skeira97/super-hardening-releases/releases/latest/download/SHA256SUMS.txt) · [All releases](https://github.com/skeira97/super-hardening-releases/releases)

## Get started

1. Download **CorelySetup.exe** for 64-bit Windows 10 or 11. Check the release notes for signing information. Windows may show an unknown publisher warning for unsigned installers.
2. Compare the installer hash with the published checksum. If it differs, stop. A matching hash checks that the file matches the release. It does not verify the publisher.
3. Run the installer and choose your account or all users. Open **Corely → Home → Run Smart Scan**. Choose **Scan details** to review the results before making changes.

<details>
<summary>Check the download in PowerShell</summary>

Open PowerShell in your download folder and run

```powershell
Get-FileHash -LiteralPath .\CorelySetup.exe -Algorithm SHA256
```

Compare the result with the value for `CorelySetup.exe` in `SHA256SUMS.txt`.

</details>

## Updates and removal

To update manually, close Corely and run the latest installer from [GitHub Releases](https://github.com/skeira97/super-hardening-releases/releases/latest). To remove Corely, use **Settings → Apps** in Windows.
