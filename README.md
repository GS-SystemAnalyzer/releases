<p>
  <img src="./logo-radar.svg" alt="GS System Analyzer" width="84" height="84" />
</p>

# GS System Analyzer — Official Binary Releases

<p>
  <a href="https://github.com/GS-SystemAnalyzer/releases/releases/tag/v0.9.0-beta"><img src="https://img.shields.io/badge/Download-v0.9.0--beta_(Release_Page)-00BCD4?style=for-the-badge&logo=github&logoColor=white" alt="Download v0.9.0-beta Release Page" /></a>&nbsp;
  <a href="https://github.com/GS-SystemAnalyzer/releases/releases/download/v0.9.0-beta/GS-System-Analyzer-0.9.0-beta-win-x64-setup.exe"><img src="https://img.shields.io/badge/Direct_Installer-.exe_(47.8_MB)-2E7D32?style=for-the-badge&logo=windows&logoColor=white" alt="Direct Installer .exe" /></a>&nbsp;
  <a href="https://gs-analyzer.tech"><img src="https://img.shields.io/badge/Website-3D_Guide-1E1E1E?style=for-the-badge&logo=astro&logoColor=18FFFF" alt="Website & 3D Guide" /></a>&nbsp;
  <a href="https://discord.gg/wxjJQCgS7"><img src="https://img.shields.io/badge/Community-Join_Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Join Discord" /></a>
</p>

This repository distributes official Windows binary installers and SHA-256 checksums for **GS System Analyzer** (`Windows 10 1809+` / `Windows 11`, x64). Source code remains proprietary (`COPYRIGHT.md`).

## Verify Checksum Before Installing (PowerShell)

```powershell
Get-FileHash .\GS-System-Analyzer-0.9.0-beta-win-x64-setup.exe -Algorithm SHA256
```

Expected SHA-256 for `v0.9.0-beta`:

```text
DF6BE556D8DABED0B0872F2DE3FC58002D81364583DDDDCEAA15D5081DEADAFC
```

## First-Run Notes (Windows Beta 1)
- **Unsigned binary / SmartScreen disclosure:** Windows Beta 1 binaries are unsigned, so Windows SmartScreen may show an *"Unknown publisher"* prompt. Microsoft Defender scanned the `v0.9.0-beta` installer with *No malware detected*. Verify the SHA-256 checksum first, then click **More info → Run anyway**. *Never disable Windows Defender, SmartScreen, or OS security protections.*
- **Optional PawnIO 2.2.0 driver:** Left unchecked by default (including under `/SILENT`). Opt in only if you want full Windows motherboard/CPU/fan/power thermal sensors, and manually restart **GS System Analyzer** as Administrator to grant sensor access.
- **Privacy reminder:** When sharing logs, exported scan reports, or screenshots in Discord or GitHub Issues, redact your Windows username, personal file paths, and any session tokens.

## Copyright & Third-Party Notices
Copyright (c) 2026 Iseoluwa Olowogoke. All Rights Reserved (`COPYRIGHT.md`). Third-party notices are recorded in [NOTICE](NOTICE).
