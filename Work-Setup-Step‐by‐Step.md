## 🟦 Part 1 — Windows Terminal & PowerShell

### 1. Terminal Fonts & Colors

* Installed **JetBrainsMono Nerd Font Mono (NFM)** via `winget`.
* Set **PowerShell profile** in Windows Terminal to:

  * Font face: `JetBrainsMono NFM`
  * Color scheme: **Solarized Dark**
  * Kept **PowerShell as the default shell** (best practice for Windows).

### 2. PowerShell + Starship Prompt

* Installed **Starship** via `winget`.
* Fixed `$PROFILE` so it only contains **one init block**:

  ```powershell
  $env:STARSHIP_CONFIG = "$env:USERPROFILE\.config\starship.toml"
  Invoke-Expression (& starship init powershell)
  ```
* Removed duplicate lines and ensured Chocolatey tab-completions still load.
* Created a **Windows-side `starship.toml`** (UTF-8 without BOM) for a **minimal Solarized prompt**:

  * Shows: username, cwd, git branch/status, Go/Node/Python/PHP icons.
  * Clean `➜` prompt (green on success, red on error).
  * No noisy version strings, no powerline backgrounds.

**Result:** PowerShell now looks good, glyphs render correctly, and the prompt is unobtrusive but informative.

---

## 🟩 Part 2 — WSL2 Debian (Trixie)

### 1. Base Setup

* Updated apt sources and speedmaxxed mirrors with `netselect-apt`.
* Confirmed **systemd 257** is active in WSL2 (important for services).

### 2. Shell + Prompt

* Installed **zsh** and set as default.
* Installed **Starship** and applied **Gruvbox Rainbow preset**:

  * Trimmed modules → kept only Go, Node.js, Python, PHP.
  * Removed unused ones (Rust, Haskell, Kotlin, etc.).
* Config stored in `~/.config/starship.toml` (Debian side).

### 3. Windows Terminal Integration

* Created a dedicated **Debian (Gruvbox)** profile:

  ```json
  "commandline": "wsl.exe -d Debian",
  "startingDirectory": "//wsl$/Debian/home/jayjay",
  "colorScheme": "Gruvbox Dark (Material)",
  "font": { "face": "JetBrainsMono NFM", "size": 12 },
  "icon": "C:/Users/JonatanJansson/Pictures/debianlogo.png",
  "tabColor": "#1D2021",
  "useAcrylic": true,
  "opacity": 92
  ```
* Hid the **stock Debian (Vanilla)** profile for fallback only.
* Ensured new tabs open in `~/` instead of `/mnt/c/Windows/System32`.

**Result:** Debian tabs now launch straight into home, themed with Gruvbox Dark Material, proper glyph rendering, and a custom Debian logo icon.

---

## ✅ Current State

* **PowerShell (Windows)** → Solarized Dark + minimal Starship prompt (consistent, no errors).
* **WSL2 Debian** → Gruvbox Dark Material + full-featured Starship prompt (Go/Node/PHP/Python visible).
* **Windows Terminal** → Profiles clearly separated:

  * PowerShell (default, Solarized).
  * Debian (Gruvbox, customized).
  * Debian (Vanilla, hidden backup).
