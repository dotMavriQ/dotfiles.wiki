# 🚀 Full Dev Environment Setup (Windows Terminal + PowerShell + WSL2 Debian)

This guide explains **everything we installed and configured**, in the **right order**, with commands, what each tool does, and why it improves your workflow. Think of it as a single playbook: follow top to bottom, and you’ll end up with the same environment.

---

## 🟦 Windows Side (Terminal + PowerShell)

### 1. Fonts

```powershell
winget install -e --id DEVCOM.JetBrainsMonoNerdFont
```

✅ Installs **JetBrainsMono Nerd Font Mono (NFM)** — a programming font with all the **Nerd Font glyphs**.
👉 Needed for Starship, icons (branch symbols, runtime logos) to render correctly.

---

### 2. Windows Terminal Profile (PowerShell default)

* Open Terminal → Settings → `settings.json`
* PowerShell kept as **default shell** (best practice for Windows).
* Applied **Solarized Dark** color scheme.
* Set font:

```json
"font": { "face": "JetBrainsMono NFM", "size": 12 }
```

👉 This ensures PowerShell looks clean, readable, and consistent.

---

### 3. Starship Prompt (PowerShell)

```powershell
winget install -e --id Starship.Starship
```

Configure `$PROFILE`:

```powershell
notepad $PROFILE
```

Paste:

```powershell
$env:STARSHIP_CONFIG = "$env:USERPROFILE\.config\starship.toml"
Invoke-Expression (& starship init powershell)

# keep Chocolatey tab-completions
$ChocolateyProfile = "$env:ChocolateyInstall\helpers\chocolateyProfile.psm1"
if (Test-Path($ChocolateyProfile)) {
  Import-Module "$ChocolateyProfile"
}
```

Create config:

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.config"
notepad $env:USERPROFILE\.config\starship.toml
```

Minimal **Solarized-friendly config**:

```toml
"$schema" = "https://starship.rs/config-schema.json"

palette = "solarized_dark"
[palettes.solarized_dark]
base03="#002b36"
base02="#073642"
base01="#586e75"
base00="#657b83"
base0 ="#839496"
base1 ="#93a1a1"
base2 ="#eee8d5"
base3 ="#fdf6e3"
yellow="#b58900"
orange="#cb4b16"
red   ="#dc322f"
magenta="#d33682"
violet="#6c71c4"
blue  ="#268bd2"
cyan  ="#2aa198"
green ="#859900"

format = "$username$directory$git_branch$git_status$golang$nodejs$python$php$line_break$character"

[username]
show_always = true
format = "[$user]($style) "
style_user = "fg:base1"
style_root = "fg:red"

[directory]
format = "[$path]($style) "
style = "bold fg:base2"
truncation_length = 3
truncate_to_repo = true
truncation_symbol = "…/"

[git_branch]
format = "on [$symbol$branch]($style) "
symbol = " "
style = "fg:blue"

[git_status]
style = "fg:base1"
format = "([$all_status$ahead_behind]($style)) "

[golang]
format = "[$symbol]($style) "
symbol = ""
style  = "fg:cyan"

[nodejs]
format = "[$symbol]($style) "
symbol = ""
style  = "fg:green"

[python]
format = "[$symbol]($style) "
symbol = ""
style  = "fg:yellow"

[php]
format = "[$symbol]($style) "
symbol = ""
style  = "fg:violet"

[character]
success_symbol = "[➜](bold fg:green) "
error_symbol   = "[➜](bold fg:red) "
```

👉 Result: PowerShell shows **who/where you are, git branch & status, runtime logos, and a clean prompt arrow**. No noise.

---

## 🟩 WSL2 Debian Side

### 1. Install Essentials

```sh
sudo apt-get update
sudo apt-get install -y zsh git curl fzf git-delta wslu
```

* `zsh` → better shell.
* `fzf` → fuzzy search for history, files, branches.
* `git-delta` → pretty side-by-side diffs.
* `wslu` → lets you `open` URLs in Windows.

---

### 2. Switch to zsh

```sh
chsh -s $(which zsh)
```

👉 Ensures every login uses zsh instead of bash.

---

### 3. Starship Prompt (Debian)

Installed via Windows earlier → same binary works in WSL.
Config: `~/.config/starship.toml` (Debian side).
👉 We themed it with **Gruvbox Dark Material**.

---

### 4. Windows Terminal Integration

Added **custom Debian profile** in `settings.json`:

```json
{
  "guid": "{64ab1703-b474-5226-8c32-6394bb859a41}",
  "name": "Debian (Gruvbox)",
  "commandline": "wsl.exe -d Debian ~",
  "startingDirectory": "//wsl$/Debian/home/jayjay",
  "colorScheme": "Gruvbox Dark (Material)",
  "font": { "face": "JetBrainsMono NFM", "size": 12 },
  "icon": "C:/Users/JonatanJansson/Pictures/debianlogo.png",
  "tabColor": "#1D2021",
  "useAcrylic": true,
  "opacity": 92
}

```

<img width="256" height="256" alt="debianlogo" src="https://github.com/user-attachments/assets/28781c13-f344-48ef-9595-278d22f0eeb8" /> 
^ debianlogo.jpg

👉 Opens Debian in home dir (not `/mnt/c/Windows`), themed Gruvbox, proper icon.

---

### 5. `.zshrc` (Final Config)

```zsh
# PATH
export PATH="$HOME/bin:$PATH"
export PATH="$HOME/.local/bin:$PATH"
export EDITOR="nano"

# History
HISTSIZE=50000
SAVEHIST=50000
HISTFILE="$HOME/.zsh_history"
setopt INC_APPEND_HISTORY SHARE_HISTORY HIST_IGNORE_ALL_DUPS HIST_REDUCE_BLANKS

# Aliases
alias l='ls -lah'
alias ll='ls -lAh'
alias g='git'
alias ..='cd ..'
alias ...='cd ../..'

command -v batcat >/dev/null && alias bat='batcat'
command -v fdfind >/dev/null && alias fd='fdfind'

# fzf
[ -f ~/.fzf.zsh ] && source ~/.fzf.zsh
[ -f /usr/share/doc/fzf/examples/key-bindings.zsh ] && source /usr/share/doc/fzf/examples/key-bindings.zsh

# Language runtimes
if [ -d /usr/local/go/bin ] || [ -d "$HOME/go" ]; then
  export GOPATH="$HOME/go"
  export GOBIN="$GOPATH/bin"
  export PATH="/usr/local/go/bin:$GOBIN:$PATH"
fi

export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && . "$NVM_DIR/nvm.sh"
[ -s "$NVM_DIR/bash_completion" ] && . "$NVM_DIR/bash_completion"

if [ -d "$HOME/.config/composer/vendor/bin" ]; then
  export PATH="$HOME/.config/composer/vendor/bin:$PATH"
fi

# WSL niceties
alias pbcopy='clip.exe'
alias pbpaste='powershell.exe -NoProfile -Command "Get-Clipboard"'
if command -v wslview >/dev/null; then
  alias open='wslview'
else
  alias open='powershell.exe -NoProfile -Command Start-Process'
fi

export LESS='-R'
export GREP_OPTIONS='--color=auto' 2>/dev/null || true

# SSH agent
if ! pgrep -u "$USER" ssh-agent >/dev/null 2>&1; then
  eval "$(ssh-agent -s)" >/dev/null
fi
if ! ssh-add -l >/dev/null 2>&1; then
  [ -f "$HOME/.ssh/id_ed25519_nordhealth" ] && ssh-add "$HOME/.ssh/id_ed25519_nordhealth" >/dev/null
  [ -f "$HOME/.ssh/id_ed25519_personal" ]   && ssh-add "$HOME/.ssh/id_ed25519_personal"   >/dev/null
fi

# Prompt
eval "$(starship init zsh)"
```

👉 Why:

* Paths for Python/Go/Node/PHP → no “command not found.”
* Aliases → faster navigation.
* fzf integration → instant fuzzy search.
* SSH agent → auto-loads keys once.
* Starship → clean, info-rich prompt.

---

## ✅ End State

* **PowerShell** → Solarized Dark + minimal Starship prompt.
* **Debian** → Gruvbox Dark Material + expanded `.zshrc` with SSH, runtimes, fzf, git-delta.
* **Terminal** → clean separation of profiles, correct fonts, custom Debian icon, acrylic blur.

Everything works together: Windows-side default stays PowerShell (best practice), Debian profile is fully dev-ready, and Starship gives a consistent cross-shell UX.

---

Would you like me to **expand this doc into a Markdown file** (with headings, code fences, and inline notes) so you can just drop it into your personal wiki/Obsidian?
