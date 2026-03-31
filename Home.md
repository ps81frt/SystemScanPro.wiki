<html>
<body>
<!--StartFragment--><html><head></head><body><h1>SystemScanPRO Wiki</h1>
<blockquote>
<p>Windows forensic and malware analysis scanner — v7.3.1<br>
Author: <a href="https://github.com/ps81frt">ps81frt</a> · <a href="https://github.com/ps81frt/SystemScanPro">Repository</a></p>
</blockquote>
<hr>
<h2>Navigation</h2>

Page | Description
-- | --
[[Overview]] | What SystemScanPRO does and how it works
[[Installation]] | Download, setup, and folder structure
[[Usage]] | GUI, CLI, keyboard shortcuts, output files
[[Scan-Modules]] | All 76 scan modules explained
[[Detection-Engine]] | Risk scoring, labels, and global compromise score
[[Fixlist-Reference]] | All 58 fixlist commands with syntax
[[VirusTotal-Integration]] | Hash lookup via VirusTotal API v3
[[Snapshot-and-Diff]] | JSON snapshots and scan comparison
[[Companion-Modules]] | SSCore and SSProCheck optional companions
[[FAQ-and-Troubleshooting]] | Common issues and solutions
[[Comparison]] | SystemScanPRO vs Autoruns, FRST, Malwarebytes
[[Changelog]] | Version history


<hr>
<h2>Quick Start</h2>
<pre><code>1. Download SystemScanPRO.exe from Releases
2. Place it in C:\Tools\SystemScanPRO\
3. Right-click → Run as administrator
4. Press F5 to start the scan
</code></pre>
<h2>Requirements</h2>
<ul>
<li>Windows 10 or 11 (64-bit)</li>
<li>PowerShell 5.1+</li>
<li>Administrator privileges (recommended)</li>
<li>No Python installation required — runtime is bundled</li>
</ul>
<hr>
<h2>Important Notice</h2>
<blockquote>
<p>The source code is <strong>not publicly available</strong>. This repository distributes the compiled executable only.<br>
Antivirus false positives are expected with PyInstaller executables. See [[FAQ-and-Troubleshooting]] for submission links.</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html># SystemScanPRO Wiki

> Windows forensic and malware analysis scanner — v7.3.1  
> Author: [[ps81frt](https://github.com/ps81frt)](https://github.com/ps81frt) · [[Repository](https://github.com/ps81frt/SystemScanPro)](https://github.com/ps81frt/SystemScanPro)

---

## Navigation

| Page | Description |
|------|-------------|
| [[Overview]] | What SystemScanPRO does and how it works |
| [[Installation]] | Download, setup, and folder structure |
| [[Usage]] | GUI, CLI, keyboard shortcuts, output files |
| [[Scan-Modules]] | All 76 scan modules explained |
| [[Detection-Engine]] | Risk scoring, labels, and global compromise score |
| [[Fixlist-Reference]] | All 58 fixlist commands with syntax |
| [[VirusTotal-Integration]] | Hash lookup via VirusTotal API v3 |
| [[Snapshot-and-Diff]] | JSON snapshots and scan comparison |
| [[Companion-Modules]] | SSCore and SSProCheck optional companions |
| [[FAQ-and-Troubleshooting]] | Common issues and solutions |
| [[Comparison]] | SystemScanPRO vs Autoruns, FRST, Malwarebytes |
| [[Changelog]] | Version history |

---

## Quick Start

```
1. Download SystemScanPRO.exe from Releases
2. Place it in C:\Tools\SystemScanPRO\
3. Right-click → Run as administrator
4. Press F5 to start the scan
```

## Requirements

- Windows 10 or 11 (64-bit)
- PowerShell 5.1+
- Administrator privileges (recommended)
- No Python installation required — runtime is bundled

---

## Important Notice

> The source code is **not publicly available**. This repository distributes the compiled executable only.  
> Antivirus false positives are expected with PyInstaller executables. See [[FAQ-and-Troubleshooting]] for submission links.
