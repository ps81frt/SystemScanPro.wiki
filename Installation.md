<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Installation</h1>
<p>SystemScanPRO is fully portable. No installer, no wizard, no registry entries required.</p>
<hr>
<h2>Requirements</h2>

Component | Required | Notes
-- | -- | --
Windows 10 / 11 (64-bit) | Yes | Only supported OS
PowerShell 5.1+ | Yes | Used for tasks, Authenticode, PnP, event logs, partitions, BCD
Python | No | Bundled inside the .exe by PyInstaller
Administrator account | Recommended | Required for full deep scan
SSCore.exe | No | Optional kernel-level companion
SSProCheck.exe | No | Optional .NET 8/10 companion
VirusTotal API key | No | Optional — hash enrichment only
Internet connection | No | Optional — enables VirusTotal and PnP catalog links


<hr>
<h2>Steps</h2>
<h3>1. Download the executable</h3>
<p>Go to the <a href="https://github.com/ps81frt/SystemScanPro/releases">Releases page</a> and download the latest <code>SystemScanPRO.exe</code>.</p>
<h3>2. Create a dedicated folder</h3>
<pre><code>C:\Tools\SystemScanPRO\
</code></pre>
<p>Using a dedicated folder keeps scan snapshots and reports organized in one place.</p>
<h3>3. Place all files</h3>
<pre><code>C:\Tools\SystemScanPRO\
├── SystemScanPRO.exe          ← main scanner (~50 MB)
└── tools\
    ├── SSProCheck.exe         ← optional .NET 8/10 companion
    └── SSCore.exe             ← optional kernel analysis (deprecated v7.3.1+)
</code></pre>
<blockquote>
<p><code>SSCore.exe</code> and <code>SSProCheck.exe</code> are <strong>optional</strong>. If absent, Python fallbacks are used automatically. See [[Companion-Modules]] for details.</p>
</blockquote>
<hr>
<h2>Antivirus False Positives</h2>
<p><code>SystemScanPRO.exe</code> may be flagged by antivirus software including Microsoft Defender. This is a <strong>known false positive</strong> affecting self-contained Python executables compiled with PyInstaller.</p>
<p>If your security product quarantines the file, submit it for review:</p>
<ul>
<li><strong>Microsoft Defender:</strong> https://www.microsoft.com/en-us/wdsi/filesubmission</li>
<li><strong>VirusTotal:</strong> https://www.virustotal.com/gui/home/upload</li>
</ul>
<hr>
<h2>Uninstall</h2>
<p>Delete the folder. SystemScanPRO writes nothing outside its working directory.</p></body></html><!--EndFragment-->
</body>
</html># Installation

SystemScanPRO is fully portable. No installer, no wizard, no registry entries required.

---

## Requirements

| Component | Required | Notes |
|-----------|----------|-------|
| Windows 10 / 11 (64-bit) | **Yes** | Only supported OS |
| PowerShell 5.1+ | **Yes** | Used for tasks, Authenticode, PnP, event logs, partitions, BCD |
| Python | No | Bundled inside the `.exe` by PyInstaller |
| Administrator account | Recommended | Required for full deep scan |
| SSCore.exe | No | Optional kernel-level companion |
| SSProCheck.exe | No | Optional .NET 8/10 companion |
| VirusTotal API key | No | Optional — hash enrichment only |
| Internet connection | No | Optional — enables VirusTotal and PnP catalog links |

---

## Steps

### 1. Download the executable

Go to the [[Releases page](https://github.com/ps81frt/SystemScanPro/releases)](https://github.com/ps81frt/SystemScanPro/releases) and download the latest `SystemScanPRO.exe`.

### 2. Create a dedicated folder

```
C:\Tools\SystemScanPRO\
```

Using a dedicated folder keeps scan snapshots and reports organized in one place.

### 3. Place all files

```
C:\Tools\SystemScanPRO\
├── SystemScanPRO.exe          ← main scanner (~50 MB)
└── tools\
    ├── SSProCheck.exe         ← optional .NET 8/10 companion
    └── SSCore.exe             ← optional kernel analysis (deprecated v7.3.1+)
```

> `SSCore.exe` and `SSProCheck.exe` are **optional**. If absent, Python fallbacks are used automatically. See [[Companion-Modules]] for details.

---

## Antivirus False Positives

`SystemScanPRO.exe` may be flagged by antivirus software including Microsoft Defender. This is a **known false positive** affecting self-contained Python executables compiled with PyInstaller.

If your security product quarantines the file, submit it for review:

- **Microsoft Defender:** https://www.microsoft.com/en-us/wdsi/filesubmission
- **VirusTotal:** https://www.virustotal.com/gui/home/upload

---

## Uninstall

Delete the folder. SystemScanPRO writes nothing outside its working directory.