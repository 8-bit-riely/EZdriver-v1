# EZdriver

**See what’s taking up space. Compare two drives side by side. Verify what you copied.**

A portable Windows storage explorer for local drives and folders. No installer needed.

### [Download EZdriver v1 for Windows](https://github.com/8-bit-riely/EZdriver-v1/releases/download/v1.0.0/EZdriver-v1-Windows-All-Architectures.zip)

x64 · x86 · ARM64 in one ZIP · 709 KB

---

## What it does

| Tool | What you can do |
| --- | --- |
| **Drive map** | See where space goes with a live treemap, expandable folder tree, and searchable file list. |
| **Side-by-side scans** | Scan source and destination independently, swap panes, and compare the results. |
| **Transfer verification** | Review transfers and verify files instead of assuming the copy is complete. |
| **Scan history** | Save reports and baselines when you need a record to compare later. |

Scans and file operations run on your PC. Scan results flag access errors and unmeasured entries instead of silently counting them as empty.

## Start here

1. Download and extract the ZIP.
2. If you’re not sure which build you need, check **Settings → System → About → System type**.
3. Open the matching executable, pick a local drive or folder, and click **Scan**. Use **Second Drive** to open the comparison pane.

| Windows system | Open |
| --- | --- |
| 64-bit Intel or AMD | `EZdriver-x64.exe` |
| 32-bit Intel or AMD | `EZdriver-x86.exe` |
| 64-bit ARM | `EZdriver-arm64.exe` |

The ZIP includes a full **README.txt** with shortcuts, scan settings, file-transfer options, and limitations.

<details>
<summary>Verify the download (SHA-256)</summary>

```powershell
Get-FileHash .\EZdriver-v1-Windows-All-Architectures.zip -Algorithm SHA256
```

```text
229027949a3c3dcc4dad3f3f8b078e79265ea250aabc8bce13f13fb8a064c51e
```

</details>

[Report an issue](https://github.com/8-bit-riely/EZdriver-v1/issues) · [Release notes](https://github.com/8-bit-riely/EZdriver-v1/releases/tag/v1.0.0)
