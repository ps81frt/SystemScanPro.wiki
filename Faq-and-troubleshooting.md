# FAQ and Troubleshooting

---

## The tool is flagged by my antivirus

**This is a known false positive.**

Self-contained Python executables compiled with PyInstaller are commonly flagged by security software, including Microsoft Defender. The executable is not malicious.

To resolve:
- Add `SystemScanPRO.exe` to your antivirus exclusion list, or
- Submit the file for review to clear the false positive:
  - **Microsoft Defender:** https://www.microsoft.com/en-us/wdsi/filesubmission
  - **VirusTotal:** https://www.virustotal.com/gui/home/upload

---

## Some scan sections are empty or show "access denied"

Relaunch `SystemScanPRO.exe` as administrator.

Right-click the executable → **Run as administrator**. The header will change from `Admin: NO` to `Admin: YES`.

Several modules require elevated privileges to access:
- Registry hives (HKLM, SAM)
- Kernel driver enumeration
- Event log security events
- Raw MBR/disk access
- WMI subscriptions

---

## The SSCore module is skipped

`SSCore.exe` is not found in the `tools\` folder.

Ensure the folder structure is:
```
SystemScanPRO\
└── tools\
    └── SSCore.exe
```

Note: SSCore is deprecated as of v7.3.1. SSProCheck is the preferred companion. See [[Companion-Modules]].

---

## The SSProCheck module is skipped

`SSProCheck.exe` is not found in the `tools\` folder.

Python fallbacks are used automatically for SigCheck, MBR, and connectivity. The scan still runs completely — SSProCheck only improves accuracy for those three specific modules.

---

## The VirusTotal tab shows no results

Check the following:
1. Is an internet connection active? The status bar shows connectivity state.
2. Is a valid API key entered in the VirusTotal tab?
3. Has the free tier daily quota been reached? (500 lookups/day)

---

## The scan takes a long time

A full scan covering all 76 modules is thorough by design. For a faster assessment, use **Quick Scan** (⚡ button or `--quick` in CLI), which runs only 9 critical modules.

---

## How do I run in headless/CLI mode?

Use the `--scan` or `--quick` argument. See [[Usage]] for all CLI arguments and examples.

---

## Where are scan results saved?

JSON snapshots are automatically saved to the working directory (the folder where `SystemScanPRO.exe` is located) after each scan:
```
scan_YYYYMMDD_HHMMSS.json
```

Use `--output C:\MyFolder` to specify a different directory.

---

## Error handling

Every scan module is wrapped in a `try/except` block. If a module fails, an inline error message is appended to that module's output section:
```
[Erreur <module> : <exception>]
```
The scan continues uninterrupted. This means partial results are always better than no results.

---

## How do I report a bug?

Open an issue on the [[GitHub repository](https://github.com/ps81frt/SystemScanPro/issues)](https://github.com/ps81frt/SystemScanPro/issues).

For security disclosures, contact the author directly via GitHub.