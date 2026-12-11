# FreeRAM Deep Optimizer

A lightweight, **100% offline** Windows 10 & Windows 11 (64-bit) memory optimizer that reclaims unused RAM, flushes hidden system caches, and combines duplicate memory pages in seconds.

> **Zero Telemetry • Zero Background Services • Zero Registry Changes • Safe & Non-Destructive**

---

## Download (1-Click)

[![Download FreeRAM.exe](https://img.shields.io/badge/⬇️_Download_FreeRAM.exe-v2.0.1_(Windows_10%2F11_64--bit)-2ea44f?style=for-the-badge)](https://github.com/bhaveshgiradkar009-droid/FreeRAM/releases/latest/download/FreeRAM.exe)
[![Visit Download Page](https://img.shields.io/badge/🌐_Simple_Download_Website-Open_Page-0969da?style=for-the-badge)](https://bhaveshgiradkar009-droid.github.io/FreeRAM/)

> **How to run:** Double-click `FreeRAM.exe` → click **Yes** on the Administrator prompt. *(If Windows SmartScreen appears, click **More info** → **Run anyway**.)*

**Quick PowerShell Download & Run (for tech users):**
```powershell
irm https://github.com/bhaveshgiradkar009-droid/FreeRAM/releases/latest/download/FreeRAM.exe -OutFile "$env:TEMP\FreeRAM.exe"; & "$env:TEMP\FreeRAM.exe"
```

| File | Purpose | Size |
| :--- | :--- | :--- |
| **[`FreeRAM.exe`](https://github.com/bhaveshgiradkar009-droid/FreeRAM/releases/latest/download/FreeRAM.exe)** | Standalone 64-bit optimizer (recommended) | `13 KB` |
| [`Free-RAM.bat`](https://github.com/bhaveshgiradkar009-droid/FreeRAM/releases/latest/download/Free-RAM.bat) | Optional double-click wrapper (runs `--silent`) | `210 B` |
| [`clean-ram.ps1`](https://github.com/bhaveshgiradkar009-droid/FreeRAM/releases/latest/download/clean-ram.ps1) | Optional PowerShell launcher for automation | `196 B` |

---

## Why FreeRAM Frees More RAM Than Basic Cleaners

Most basic RAM cleaners only ask apps to shrink their active **Working Set**. Windows still keeps most of that memory sitting in hidden **Modified** and **Standby** caches, so very little RAM actually becomes free.

**FreeRAM Deep Optimizer** runs a **6-stage cleanup** across both user apps and Windows system caches:

```mermaid
flowchart LR
    A["1. Privileges<br/>Debug, Quota, Profile"] --> B["2. App Working Sets<br/>Trim Running Processes"]
    B --> C["3. Kernel WS Trim<br/>System-Wide Trim"]
    C --> D["4. File Cache Flush<br/>Release Cached Files"]
    D --> E["5. Modified & Standby<br/>Purge Hidden Caches"]
    E --> F["6. Page Combining<br/>Merge Duplicate Pages"]
```

---

## Observed Benchmark Results

Tested on **Windows 11 Pro (7.33 GB Total RAM)**:

```mermaid
xychart-beta
    title "Free RAM Before vs After (GB)"
    x-axis ["Test 1 (Heavy Load)", "Test 2 (Moderate Load)", "Test 3 (Normal Load)"]
    y-axis "Free RAM (GB)" 0 --> 6
    bar [1.95, 3.44, 2.79]
    bar [4.52, 5.16, 4.75]
```

| Test | Free RAM Before | Free RAM After | Total RAM Freed | RAM Used % |
| :--- | :--- | :--- | :--- | :--- |
| **Heavy Load** | `1.95 GB` | `4.52 GB` | **`+2.56 GB`** | `73%` → `38%` |
| **Moderate Load** | `3.44 GB` | `5.16 GB` | **`+1.72 GB`** | `52%` → `29%` |
| **Normal Load** | `2.79 GB` | `4.75 GB` | **`+1.96 GB`** | `61%` → `35%` |

*(Works on any RAM type or capacity—4 GB, 8 GB, 16 GB, 32 GB, 64 GB+, DDR3/DDR4/DDR5/LPDDR5.)*

---

## Basic Mode vs. Full Kernel Mode

| Feature / Stage | Basic Mode (Standard User) | Full Kernel Mode (Administrator) |
| :--- | :--- | :--- |
| **UAC Prompt** | Declined or skipped (`--no-elevate`) | Approved (or run as Admin) |
| **[1/6] Windows Privileges** | Not granted | `Debug`, `Quota`, `Profile` enabled |
| **[2/6] App Working Sets** | Trims your own non-admin apps | Trims **all** accessible user & system apps |
| **[3/6] Kernel Working Set Trim** | Skipped | Enabled |
| **[4/6] System File Cache Flush** | Skipped | Enabled |
| **[5/6] Modified & Standby Purge** | Skipped | Purges Modified, Low-Priority & Standby Lists |
| **[6/6] Physical Page Combining** | Skipped | Deduplicates shared memory pages |
| **Typical RAM Freed** | **~100 MB – 500 MB** | **~1.5 GB – 2.5+ GB** (on 8 GB PC; more on 16+ GB) |

---

## Usage & Command-Line Options

Double-click **`FreeRAM.exe`** for interactive mode (auto-closes after 4 seconds), or run from Command Prompt / PowerShell:

```bat
FreeRAM.exe [options]
```

| Flag | Description |
| :--- | :--- |
| *(no flags)* | Prompts for Admin (UAC) if needed, runs all 6 stages, pauses 4s before closing |
| `-s`, `--silent` | Exits immediately with no 4-second pause (ideal for scripts/shortcuts) |
| `--no-elevate` | Skips UAC prompt and runs in Basic Mode |
| `-h`, `--help` | Prints usage information and exits |

---

## Safety, Trade-offs & Privacy

- **No Crashes or Data Loss:** Never force-closes apps or deletes files—Windows only releases cached/inactive memory pages.
- **Normal Brief Reload:** Immediately after a deep purge, switching back to an already-open app (e.g., browser or game) may take 1–3 seconds to reload cached assets from your SSD.
- **Recommended Usage:** Run on-demand when RAM is tight or before launching heavy apps/games (avoid running in a tight nonstop loop).
- **100% Offline:** No network calls, no analytics, no background daemons, and no startup/registry edits.

---

## Verify Download (SHA-256)

For **`v2.0.1`** (`FreeRAM.exe`):

```text
55B762BFD2464BC4E60C1D0B71E60240DFD4BE66A4B38B87B5586E35D7CEFD45
```

Verify in PowerShell:

```powershell
Get-FileHash .\FreeRAM.exe -Algorithm SHA256
```

---

## License

See [LICENSE](LICENSE).
