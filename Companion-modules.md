# Companion Modules

SystemScanPRO supports two optional companion executables that extend its capabilities. Both are searched at runtime in the `tools\` subdirectory.

---

## SSProCheck.exe (recommended)

**Type:** .NET 8/10 companion (~500 KB)  
**Location:** `tools\SSProCheck.exe`  
**Status:** Preferred over SSCore as of v7.3.1

SSProCheck provides three capabilities:

### SigCheck
- Authenticode signature verification using the native Windows `WinVerifyTrust` P/Invoke API
- More accurate than PowerShell-based fallback
- Used by the **Authenticode Signatures** scan module and the `VerifySignature:` fixlist command

### MBR Raw
- Raw 512-byte MBR read via `CreateFile` on `PhysicalDrive`
- Partition table parsing and anomaly detection
- Used by the **MBR Raw** scan module

### Connectivity
- DNS + TCP + HTTP connectivity test against multiple endpoints
- Used by the **Internet Connectivity** scan module

### Fallback behavior
If `SSProCheck.exe` is absent, Python-based fallback implementations are used automatically for all three features. The scan continues without interruption.

---

## SSCore.exe (deprecated)

**Type:** Native kernel-level analysis module  
**Location:** `tools\SSCore.exe`  
**Status:** Deprecated as of v7.3.1 — SSProCheck is preferred

SSCore provided kernel-level analysis capabilities. It is still supported for compatibility but SSProCheck is now the recommended companion.

If absent, the SSCore module is silently skipped.

---

## Folder Structure

```
C:\Tools\SystemScanPRO\
├── SystemScanPRO.exe
└── tools\
    ├── SSProCheck.exe    ← recommended
    └── SSCore.exe        ← optional, deprecated
```

---

## Runtime Search Order

At startup, SystemScanPRO searches for companion modules in:
1. `tools\` subdirectory relative to `SystemScanPRO.exe`
2. Same directory as `SystemScanPRO.exe`

If neither location contains the companion, it is silently skipped and Python fallbacks activate.