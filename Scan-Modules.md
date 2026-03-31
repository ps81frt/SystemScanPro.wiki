<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Scan Modules</h1>
<p>SystemScanPRO runs <strong>76 scan modules</strong> organized in two sequential phases.</p>
<hr>
<h2>Phase 1 — Registry &amp; System Scan (22 modules)</h2>

Module | What it does
-- | --
System Information | OS version, hostname, architecture, CPU, RAM, active antivirus (via WMI), firewall status (all profiles)
Running Processes | All processes with PID, path, user, start time, multi-factor risk score. Detects baseline process masquerading
Autorun Entries | Inspects 50+ registry autorun locations: Run, RunOnce, Winlogon, Session Manager, AppInit_DLLs, KnownDLLs, LSA, NetSh, Print Monitors, Credential Providers, Shell extensions, Winsock, CLSID, Startup folders
Loaded Drivers | Enumerates kernel and file system drivers. Flags drivers loading from %TEMP% or AppData\Local\Temp as critical
PnP Devices | Reports PnP devices with configuration errors, warnings, and USB connection/disconnection history
Windows Services | All Win32 services with start type, service account, and image path. Flags non-standard service accounts
ServiceDLL | Enumerates ServiceDll values to detect svchost DLL hijacking
LSA Packages | Reads Security, Authentication, and Notification Packages from the LSA registry hive
Print Monitors | Enumerates print monitor and provider DLLs (PrintNightmare detection)
Scheduled Tasks | All active scheduled tasks. Flags suspicious script extensions and paths
Network Connections | All active TCP/UDP connections. Checks against known suspicious IPs. Inspects hosts file
Winsock / LSP | Dumps the Winsock protocol and namespace catalogs
Authenticode Signatures | Validates digital signatures of autorun executables
DLL Injection | Inspects memory maps for DLLs loaded from untrusted directories
Alternate Data Streams | Scans key directories for NTFS alternate data streams
Environment Variables | Checks PATH entries against known safe directories
DNS Cache | Dumps and flags suspicious DNS resolver cache entries
Shell Extensions | Enumerates Icon Overlay, Shell Execute Hooks, and context menu handlers
URL Protocol Handlers | Lists custom URL protocol handlers
Sensitive Registry | Checks Winlogon, IFEO, AppInit_DLLs, BHOs, IE search hooks
Installed Programs | Full installed software list with PUP/adware flagging
User Accounts | Local accounts, admin group, password policy, recently created accounts


<hr>
<p><em>See [[Detection-Engine]] for how each module's results are scored.</em></p></body></html><!--EndFragment-->
</body>
</html>