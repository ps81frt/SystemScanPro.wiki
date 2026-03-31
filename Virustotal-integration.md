<html>
<body>
<!--StartFragment--><html><head></head><body><h1>VirusTotal Integration</h1>
<p>SystemScanPRO includes an optional VirusTotal tab that allows submitting SHA256 hashes of suspicious files to the VirusTotal API v3.</p>
<hr>
<h2>Requirements</h2>
<ul>
<li>A valid VirusTotal API key (free tier available at https://www.virustotal.com)</li>
<li>An active internet connection (the feature is only active when connectivity is detected)</li>
</ul>
<hr>
<h2>How It Works</h2>
<ol>
<li>After a scan, the VirusTotal tab becomes available if internet connectivity is detected</li>
<li>Enter your VirusTotal API key in the designated field</li>
<li>Suspicious autorun executables and flagged process hashes are submitted automatically</li>
<li>Results show the detection ratio from all VirusTotal engines</li>
</ol>
<p>The scanner computes <strong>SHA256 hashes</strong> of:</p>
<ul>
<li>Flagged autorun executables</li>
<li>Suspicious running processes</li>
</ul>
<hr>
<h2>API Functions</h2>

Function | Description
-- | --
vt_query_hash(hash) | Submit a single SHA256 hash and return VirusTotal results
vt_batch_query(hashes) | Submit multiple hashes in batch


<hr>
<h2>Free Tier Limitations</h2>
<p>The VirusTotal free tier allows:</p>
<ul>
<li>4 lookups per minute</li>
<li>500 lookups per day</li>
</ul>
<p>For larger scans, consider a premium API key.</p>
<hr>
<h2>Privacy Note</h2>
<p>Submitting hashes to VirusTotal means those hashes are visible to VirusTotal and potentially other users querying the same hash. SHA256 hashes are one-way — the original file is not transmitted.</p>
<hr>
<h2>When No Results Appear</h2>
<ul>
<li>Verify your internet connection (the status bar shows connectivity state)</li>
<li>Confirm your API key is entered correctly</li>
<li>Check if the free tier daily quota has been reached</li>
</ul></body></html><!--EndFragment-->
</body>
</html>