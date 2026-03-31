<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Detection Engine</h1>
<p>SystemScanPRO uses a multi-factor detection engine that assigns a numeric risk score to every scanned item.</p>
<hr>
<h2>Item Risk Score (0–100)</h2>
<p>Each process, autorun entry, driver, or flagged file receives a score based on:</p>

Factor | Description
-- | --
Known malicious name | Match against a list of known RAT, stealer, and adware process names
Regex pattern match | Match against 50+ patterns: LOLBin abuse, C2 indicators, PowerShell obfuscation, persistence mechanisms, DLL injection calls
PUP/riskware fragment | Match against known potentially unwanted program name fragments
Suspicious path | Executable located in %TEMP% or AppData\Roaming (non-Microsoft)
Unknown publisher | Publisher is absent, untrusted, or not in the trusted publishers list
Path outside trusted dirs | Executable not in standard Windows or Program Files directories


<hr>
<h2>Global Compromise Score (0–100)</h2>
<p>After all modules complete, a single aggregate score is computed from:</p>
<ul>
<li>Number of detected malware/PUP elements</li>
<li>Active suspicious processes</li>
<li>C2 beaconing detections</li>
<li>AV/EDR tampering indicators</li>
<li>Connections to known C2 IP addresses</li>
<li>Offensive tool processes</li>
</ul>
<p>The score is displayed prominently in the GUI after each scan.</p>
<hr>
<h2>Beaconing Detection</h2>
<p>The beaconing engine detects C2-style connections using <strong>MITRE ATT&amp;CK T1071</strong> patterns:</p>
<ul>
<li>Identifies processes making regular-interval outbound connections</li>
<li>Uses thread-safe locking for concurrent analysis</li>
<li>Contributes to the Global Compromise Score</li>
</ul>
<hr>
<h2>AV/EDR Tampering Detection</h2>
<p>A dedicated module (<code>scan_av_tampering</code>) checks for:</p>
<ul>
<li>Suspicious modifications to Defender exclusion lists</li>
<li>Indicators of AV/EDR process termination</li>
<li>Registry-level tampering with security software</li>
</ul>
<hr>
<h2>Signature Database</h2>
<p>The detection engine includes an embedded <code>known_clsid.json</code> with <strong>6,287 Windows COM GUIDs</strong> used to identify non-standard COM registrations.</p>
<p>Key constant sets:</p>
<ul>
<li><code>MALICIOUS_PROCESS_NAMES</code> — known RAT/stealer/adware process names</li>
<li><code>MALICIOUS_PATTERNS</code> — 50+ regex patterns</li>
<li><code>KNOWN_C2_IPS</code> — known command-and-control IP addresses</li>
<li><code>SUSPICIOUS_DOMAINS</code> — suspicious domain fragments</li>
<li><code>AUTORUN_LOCATIONS</code> — 50+ registry autorun key paths</li>
<li><code>TRUSTED_PUBLISHERS</code> — verified publisher names</li>
<li><code>MALICIOUS_EXT_IDS</code> — known malicious browser extension IDs</li>
</ul>
<hr>
<h2>FRST-Compatible Report</h2>
<p>After scoring, a Farbar Recovery Scan Tool (FRST)-compatible text report is generated. It lists:</p>
<ul>
<li>Suspicious processes</li>
<li>Autorun entries</li>
<li>Services</li>
<li>Scheduled tasks</li>
<li>Network state</li>
</ul>
<p>This format is compatible with standard malware removal workflows.</p></body></html><!--EndFragment-->
</body>
</html>