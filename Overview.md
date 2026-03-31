<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Overview</h1>
<p>SystemScanPRO is a standalone Windows forensic scanner built in Python, distributed as a single compiled executable. It performs in-depth static and behavioral analysis of Windows 10/11 systems to detect malware, persistence mechanisms, suspicious configurations, and indicators of compromise (IOCs).</p>
<hr>
<h2>Key Characteristics</h2>
<ul>
<li><strong>100% offline capable</strong> — no internet required for core scanning</li>
<li><strong>Portable</strong> — no installation, no registry entries</li>
<li><strong>Self-contained</strong> — Python runtime, psutil, reportlab, and tkinter are all bundled inside the <code>.exe</code></li>
<li><strong>Single file</strong> — <code>SystemScanPRO.exe</code> (~50 MB) contains all 76 scan modules</li>
<li><strong>Optional enrichment</strong> — VirusTotal hash lookups when internet is detected</li>
</ul>
<hr>
<h2>Two-Phase Architecture</h2>
<p>The scanner runs sequentially in two phases:</p>
<h3>Phase 1 — Registry &amp; System Scan</h3>
<p>Deep registry inspection, running processes, loaded drivers, services, and network state.</p>
<h3>Phase 2 — Addition Scan</h3>
<p>Forensic artefacts, execution history, browser state, persistence paths, event logs, partitions, BCD, WMI, and connectivity.</p>
<hr>
<h2>What Gets Detected</h2>

Category | Examples
-- | --
Persistence mechanisms | Autoruns (50+ registry locations), scheduled tasks, services, WMI subscriptions
Process threats | RATs, stealers, process masquerading, LOLBin abuse
Network threats | C2 beaconing (MITRE T1071), known C2 IPs, suspicious DNS entries
Browser threats | Malicious extensions, hijacked policies, search/homepage hijacks
Firmware/boot | MBR anomalies, BCD manipulation, Secure Boot status
AV/EDR tampering | Defender exclusions, tampering indicators
Execution history | Amcache, Shimcache, BAM/DAM, UserAssist, MUICache, Prefetch


<hr>
<h2>Output</h2>
<p>After each scan:</p>
<ul>
<li>Results are displayed in a <strong>13-tab GUI</strong></li>
<li>A <strong>JSON snapshot</strong> is saved automatically to the working directory</li>
<li>An <strong>FRST-compatible text report</strong> is generated</li>
<li>Export formats: TXT, PDF, JSON, CSV, HTML, FRST TXT, BBCode</li>
</ul>
<hr>
<h2>Global Compromise Score</h2>
<p>A single score from <strong>0 to 100</strong> is computed after the scan, aggregating:</p>
<ul>
<li>Detected malware/PUP count</li>
<li>Active suspicious processes</li>
<li>C2 beaconing detections</li>
<li>AV/EDR tampering indicators</li>
<li>Connections to known C2 IPs</li>
<li>Offensive tool processes</li>
</ul>
<hr>
<p><em>See [[Scan-Modules]] for the full list of 76 modules, or [[Detection-Engine]] for how scoring works.</em></p></body></html><!--EndFragment-->
</body>
</html>