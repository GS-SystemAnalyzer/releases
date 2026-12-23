# GS System Analyzer — Official Binary Releases

This repository distributes official Windows binary installers and SHA-256 checksums for **GS System Analyzer** (`Windows 10 1809+` / `Windows 11`, x64). Source code remains proprietary (`COPYRIGHT.md`).

- **Latest Release:** [Releases](https://github.com/GS-SystemAnalyzer/releases/releases)
- **Website & Architecture Guide:** https://gs-analyzer.tech
- **Tester Community & Bug Reports:** https://discord.gg/wxjJQCgS7

## Verify Checksum Before Installing (PowerShell)

```powershell
Get-FileHash .\GS-System-Analyzer-0.9.0-beta-win-x64-setup.exe -Algorithm SHA256
```

Compare the output against the `.sha256` file attached to each release.

## First-Run Notes (Windows Beta 1)
- **Unsigned binary / SmartScreen disclosure:** Windows Beta 1 binaries are unsigned, so Windows SmartScreen may show an *"Unknown publisher"* prompt. Microsoft Defender scanned the `v0.9.0-beta` installer with *No malware detected*. Verify the SHA-256 checksum first, then click **More info → Run anyway**. *Never disable Windows Defender, SmartScreen, or OS security protections.*
- **Optional PawnIO 2.2.0 driver:** Left unchecked by default (including under `/SILENT`). Opt in only if you want full Windows motherboard/CPU/fan/power thermal sensors, and manually restart **GS System Analyzer** as Administrator to grant sensor access.
- **Privacy reminder:** When sharing logs, exported scan reports, or screenshots in Discord or GitHub Issues, redact your Windows username, personal file paths, and any session tokens.

## Copyright & Third-Party Notices
Copyright (c) 2026 Iseoluwa Olowogoke. All Rights Reserved (`COPYRIGHT.md`). Third-party notices are recorded in [NOTICE](NOTICE).
