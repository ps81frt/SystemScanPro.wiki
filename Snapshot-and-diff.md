<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Snapshot and Diff Engine</h1>
<p>SystemScanPRO automatically saves a JSON snapshot after every scan, enabling comparison between two scan states.</p>
<hr>
<h2>Snapshot File</h2>
<p>Each scan saves a JSON snapshot to the working directory:</p>
<pre><code>scan_YYYYMMDD_HHMMSS.json
</code></pre>
<p>The snapshot contains the full output of all scan modules in a structured format.</p>
<hr>
<h2>Comparing Two Snapshots</h2>
<p>To identify what changed between two scans (e.g., before and after a suspected infection):</p>
<ol>
<li>Open the Snapshot tab in the GUI</li>
<li>Load two snapshot files</li>
<li>The diff engine displays <strong>added</strong> and <strong>removed</strong> lines per module</li>
</ol>
<p>This is useful for:</p>
<ul>
<li>Detecting new persistence entries added between scans</li>
<li>Identifying newly installed programs or services</li>
<li>Tracking registry changes over time</li>
<li>Comparing before/after remediation</li>
</ul>
<hr>
<h2>Diff Output Format</h2>
<p>The diff is organized per module. Each module section shows:</p>
<pre><code>[Module Name]
+ Added line (present in second scan, absent in first)
- Removed line (present in first scan, absent in second)
</code></pre>
<hr>
<h2>Use Cases</h2>

Scenario | How to use
-- | --
Baseline comparison | Take a clean scan, then scan after a suspicious event
Remediation verification | Compare before and after running a fixlist
Incident response | Identify exactly what changed on the system
Periodic monitoring | Schedule weekly scans and compare snapshots


<hr>
<h2>CLI Snapshot</h2>
<p>Snapshots are always saved automatically in both GUI and CLI modes. The working directory is:</p>
<ul>
<li>The folder containing <code>SystemScanPRO.exe</code> by default</li>
<li>A custom directory if <code>--output</code> is specified</li>
</ul></body></html><!--EndFragment-->
</body>
</html>