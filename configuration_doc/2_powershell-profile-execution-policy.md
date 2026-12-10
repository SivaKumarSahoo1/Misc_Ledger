# PowerShell Profile & Execution Policies Guide

## 1. PowerShell Startup Profile (`$PROFILE`)

- **What it is:** A startup script that PowerShell executes automatically from top to bottom every time you open a new PowerShell window or terminal tab.
- **Default file location (Windows PowerShell 5.1):**
  ```text
  C:\Users\KIIT\OneDrive\Documents\WindowsPowerShell\Microsoft.PowerShell_profile.ps1
  ```
  _(Note: PowerShell 7 `pwsh` uses a separate `Documents\PowerShell\` folder. Windows does not create this file or folder until you create it manually.)_

---

## 2. Useful `$PROFILE` Commands

- **Create `$PROFILE` (including missing folders) and add `mise` activation + startup message:**
  ```powershell
  New-Item -Path $PROFILE -ItemType File -Force | Out-Null
  Add-Content $PROFILE "mise activate pwsh | Out-String | Invoke-Expression`nWrite-Host 'mise is activate' -ForegroundColor Green"
  ```
- **View current `$PROFILE` contents:**
  ```powershell
  Get-Content $PROFILE
  ```
- **Edit `$PROFILE` in Notepad:**
  ```powershell
  notepad $PROFILE
  ```
- **Reload `$PROFILE` in an already-open terminal without restarting:**
  ```powershell
  . $PROFILE
  ```

---

## 3. Script Execution Policy

Windows sets the default execution policy to `Restricted`, which blocks local `.ps1` scripts (including `$PROFILE`) from running.

- **Allow local scripts while keeping protection against untrusted internet scripts:**
  ```powershell
  Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
  ```
- **Where it saves:** Updates your user registry key (`HKEY_CURRENT_USER\SOFTWARE\Microsoft\PowerShell\1\ShellIds\Microsoft.PowerShell`) without needing Administrator rights.
- **Inspect active policies across all scopes:**
  ```powershell
  Get-ExecutionPolicy -List
  ```
- **Reset back to default (if ever needed):**
  ```powershell
  Set-ExecutionPolicy -ExecutionPolicy Undefined -Scope CurrentUser
  ```

---
