# FreeRAM Deep Optimizer

A lightweight, 100% offline Windows 10/11 (64-bit) memory optimizer that frees unused RAM and system caches safely in one click.

## Download
Download the latest `FreeRAM.exe` from the **[Releases](../../releases/latest)** page.

## Features
- **Deep Windows Memory Cleanup:** Trims inactive process memory, flushes the Windows System File Cache, purges Modified & Standby memory lists, and combines duplicate memory pages.
- **Zero Dependencies:** Works out-of-the-box on 64-bit Windows 10 and Windows 11.
- **100% Offline & Private:** Zero telemetry, zero internet connections, zero background services, and no registry or startup modifications.

## Usage
Double-click `FreeRAM.exe` (or run `Free-RAM.bat`), or run from a terminal:

```bat
FreeRAM.exe [options]
```

### Options
- `-s`, `--silent` — Exit immediately without the 4-second pause.
- `--no-elevate` — Run without prompting for Administrator (UAC) rights (basic working-set trim only).
- `-h`, `--help` — Show usage information and exit.

## Administrator (UAC) Note
Deep kernel cache and Standby List purging require **Administrator** privileges. When launched from a standard session, `FreeRAM.exe` requests UAC elevation. If you decline UAC, it safely falls back to basic mode.

## Verify Download (SHA-256)
For `v2.0.1` (`FreeRAM.exe`):
```text
55B762BFD2464BC4E60C1D0B71E60240DFD4BE66A4B38B87B5586E35D7CEFD45
```
Verify in PowerShell:
```powershell
Get-FileHash .\FreeRAM.exe -Algorithm SHA256
```

## License
See [LICENSE](LICENSE).
