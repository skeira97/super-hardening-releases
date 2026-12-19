# Corely for Windows

Review Windows protection, find files that take up space and manage startup apps in one place.

[![Download Corely 1.8.10 for Windows x64](https://img.shields.io/badge/Download_Corely-1.8.10-0078D4?style=for-the-badge)](https://github.com/skeira97/super-hardening-releases/releases/download/v1.8.10/CorelySetup.exe)

[Release notes](https://github.com/skeira97/super-hardening-releases/releases/tag/v1.8.10) · [SHA-256 checksum](https://github.com/skeira97/super-hardening-releases/releases/download/v1.8.10/SHA256SUMS.txt) · [All releases](https://github.com/skeira97/super-hardening-releases/releases)

## Get started

1. Download **CorelySetup.exe** for 64-bit Windows 10 or 11. Version 1.8.10 is unsigned. Windows may show an unknown publisher warning.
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
