# GitHub & SSH Key Setup Guide

## 1. Why SSH Keys Are Required
* **Passwords are disabled** for terminal Git operations on GitHub.
* **No manual tokens needed:** SSH replaces Personal Access Tokens (PATs) with an automatic cryptographic handshake.
* **How it works:** You generate a **Public Key (`.pub`)** uploaded to GitHub (the padlock) and keep a **Private Key** strictly on your computer (the key).

---

## 2. Generate Your Primary SSH Key

1. **Generate an Ed25519 key pair:**
   ```powershell
   ssh-keygen -t ed25519 -C "your_email@example.com"
   ```
   *(Press **Enter** to accept the default path `~/.ssh/id_ed25519`, and optionally set a passphrase.)*

2. **Copy the public key to your clipboard:**
   ```powershell
   Get-Content ~/.ssh/id_ed25519.pub | Set-Clipboard
   ```

3. **Add the key to GitHub:**
   * Go to **GitHub → Settings → SSH and GPG keys → New SSH key**.
   * Give it a descriptive title and paste the copied key.

4. **Test the connection:**
   ```powershell
   ssh -T git@github.com
   ```
   *(Type `yes` when prompted to verify host authenticity on the first connection; GitHub will be saved to `~/.ssh/known_hosts`.)*

---

## 3. Using Multiple GitHub Accounts on One PC
GitHub requires a unique SSH key per account.

1. **Generate a second key with a custom filename:**
   ```powershell
   ssh-keygen -t ed25519 -C "second_email@example.com"
   ```
   When prompted for the save location, enter a distinct path such as:
   ```text
   ~/.ssh/id_ed25519_work
   ```

2. **Copy and add the second `.pub` key** to your second GitHub account.

3. **Map both keys in `~/.ssh/config`:**
   ```text
   # Default / Personal Account
   Host github.com
     HostName github.com
     User git
     IdentityFile ~/.ssh/id_ed25519

   # Second Account
   Host github-work
     HostName github.com
     User git
     IdentityFile ~/.ssh/id_ed25519_work
   ```

4. **Clone repositories using the custom host alias:**
   ```powershell
   git clone git@github-work:username/repository.git
   ```
