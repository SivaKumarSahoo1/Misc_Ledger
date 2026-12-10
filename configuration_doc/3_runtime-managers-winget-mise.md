# Runtime & Package Managers (`winget` & `mise`)

## 1. Windows Package Manager (`winget`)
Microsoft's built-in CLI tool to install, upgrade, and uninstall Windows software without browser downloads or setup wizards.

* **Search for software:**
  ```powershell
  winget search mise
  ```
* **Install a program:**
  ```powershell
  winget install jdx.mise
  ```
* **Check available updates:**
  ```powershell
  winget upgrade
  ```
* **Upgrade all supported apps:**
  ```powershell
  winget upgrade --all
  ```
* **Uninstall a program:**
  ```powershell
  winget uninstall Schniz.fnm
  ```

---

## 2. `mise` (Multi-Language Runtime Manager)
A single, fast CLI tool that manages language engines (Node.js, Python, Java, Go, Rust) per project or globally.

* **Default `winget` installation path:**
  ```text
  C:\Users\KIIT\AppData\Local\Microsoft\WinGet\Packages\jdx.mise_Microsoft.Winget.Source_8wekyb3d8bbwe\mise\bin
  ```
* **Setup note:** Ensure this folder path (without `\mise.exe`) is added to your Windows User `Path` environment variable, then restart your terminal/editor so it picks up the updated `Path`.

---

## 3. Essential `mise` Commands

* **Install & use Node only inside the current repository** *(creates a `mise.toml` file in the repo)*:
  ```powershell
  mise use node@lts
  ```
* **Pin a specific Node version for the current repo:**
  ```powershell
  mise use node@22
  ```
* **Install a runtime globally across your PC:**
  ```powershell
  mise use --global node@lts
  ```
* **Check installed/active versions & verify:**
  ```powershell
  mise list
  node -v
  npm -v
  ```
* **Upgrade all `mise`-managed tools:**
  ```powershell
  mise upgrade
  ```

---

## 4. Runtime Manager vs. Dependency Manager

| Role | Tool Examples | What It Manages |
| :--- | :--- | :--- |
| **Runtime Version Manager** (`mise`) | `mise`, `fnm`, `nvm`, `pyenv` | Installs and switches **language engines** themselves (e.g., Node 20 vs. 22, Python 3.12 vs. 3.13). |
| **Package & Dependency Manager** | **Node:** `npm`, `pnpm`, `yarn`<br>**Python:** `uv`, `poetry`, `pip` | Manages **project libraries/packages** and lockfiles (`package.json`, `pyproject.toml`). |

> **Tip:** `mise` does not replace `npm`, `uv`, or `poetry`, though you can install CLI tools like `uv` or `poetry` through `mise` (e.g., `mise use uv`).
