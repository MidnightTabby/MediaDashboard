# How to Use the CHRONO-PULSE Apply Script

Heads-up: **CHRONO-PULSE** helps you line up messed-up file dates (like **Created** and **Modified** timestamps) across your files when things get out of sync (`PARTIAL` or `DRIFT`).

When you click **Script**, your browser downloads a PowerShell file (`*_APPLY.ps1`) tailored to the rows currently filtered in your view.

---

## 1. Quick Vibe Check Before You Run It

* **What it actually does:** It updates `LastWriteTime` (Modified) and `CreationTime` (Created) on local files that match your filtered list, using CHRONO-PULSE's resolved candidate dates.
* **Why `Script` locks after one click:** Once generated for the current view, the button locks so you don't accidentally download or run duplicate batches by mistake. Change your filter or view if you need a fresh batch.
* **Pro tip:** If you're touching a huge folder of photos, videos, or project files for the first time, test on a small filtered batch first so you can see the result with zero stress.

---

## 2. Run the Script in 3 Quick Steps

### Step 1: Save the `.ps1` file somewhere obvious
Put the downloaded `*_APPLY.ps1` file in a folder you can easily find (for example, your Downloads or project folder).

### Step 2: Open PowerShell
Press `Win` (or open Spotlight / Terminal on Windows), type **PowerShell**, and open **Windows PowerShell** or **Terminal**.

### Step 3: Run it
Navigate to the folder where you saved the file and run it:

```powershell
cd "C:\path\to\your\folder"
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\c-pulse_YYYYMMDD_HHMMSS_APPLY.ps1