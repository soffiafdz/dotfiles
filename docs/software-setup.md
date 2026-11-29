# Software Setup Guide

Reference for setting up machines after formatting.

## Cross-Platform Software

| Category | App | Linux (Artix) | macOS | Notes |
|----------|-----|---------------|-------|-------|
| **Terminal** | Kitty | `pacman -S kitty` | `brew install --cask kitty` | Wezterm on Windows |
| **Editor** | Neovim | `pacman -S neovim` | `brew install neovim` | |
| **Shell** | Zsh + p10k | `pacman -S zsh` | included | + zsh-syntax-highlighting |
| **File Manager** | Yazi | `pacman -S yazi` | `brew install yazi` | Requires: poppler (PDF preview) |
| **Browser** | Firefox (Linux) / Zen (macOS) | `pacman -S firefox` | `brew install --cask zen` | Zen is Firefox-based |
| **Email/Calendar** | Thunderbird | `pacman -S thunderbird` | `brew install --cask thunderbird` | |
| **Tasks** | Todoist | Flatpak or AUR | `brew install --cask todoist` | |
| **Chat** | Ferdium | Flatpak or AUR | `brew install --cask ferdium` | WhatsApp, Telegram, Signal, Slack, Discord |
| **References** | Zotero | `pacman -S zotero` | `brew install --cask zotero` | + Better BibTeX |
| **E-books** | Calibre | `pacman -S calibre` | `brew install --cask calibre` | E-book mgmt + reader |
| **EPUB Reader** | Foliate | `pacman -S foliate` | Books.app (built-in) | Linux: dedicated reader; macOS: use Books or Calibre |
| **LaTeX** | Tectonic | `pacman -S tectonic` (Arch [extra]) | `brew install tectonic` | vimtex compiler. BIC workstations: see README |
| **Documents** | Pandoc | `pacman -S pandoc-cli` (Arch [extra]) | `brew install pandoc` | Markdown → PDF/DOCX |
| **PDF Reader** | Sioyek | AUR | by hand, cask disabled (`docs/imac-setup.md`) | Academic PDFs, SyncTeX |
| **PDF Simple** | Zathura | `pacman -S zathura` | `brew install zathura` | Vim-like, fast |
| **Photo Mgmt** | DigiKam | `pacman -S digikam` | `brew install --cask digikam` | |
| **Photo Edit** | ART | AUR (rawtherapee fork) | build from source | |
| **Image Edit** | GIMP | `pacman -S gimp` | `brew install --cask gimp` | |
| **Video** | mpv | `pacman -S mpv` | `brew install mpv` | |
| **Gaming** | Steam | `pacman -S steam` | `brew install --cask steam` | |
| **Passwords** | pass | `pacman -S pass` | `brew install pass` | + dmenupass. Linux: pinentry-qt also needs `pacman -S --asdeps kwindowsystem kguiaddons`, or gpg fails with "No pinentry" |
| **GitHub** | gh | `pacman -S github-cli` | `brew install gh` | `gh auth login -p ssh` once per machine |
| **Remote Desktop** | RustDesk | AUR: `rustdesk-bin` | `brew install --cask rustdesk` | Access homestation remotely |

## Linux-Only (Homestation)

| Category | App | Install | Notes |
|----------|-----|---------|-------|
| **WM** | dwm | build from source | ~/Repos/dwm |
| **Launcher** | dmenu | `pacman -S dmenu` | + dmenupass, dmenumount |
| **Clipboard** | clipmenu | AUR | Super+X |
| **Screenshots** | maim + slop | `pacman -S maim slop xclip` | Super+S region to clipboard, Super+Shift+S full screen to ~/Pictures/screenshots |
| **Media Server** | Jellyfin | rootless podman container, runit service (`jellyfin/README.md`) | Not from pacman; access from Fire TV, other devices |
| **Containers** | podman, nvidia-container-toolkit | `pacman -S podman-docker buildah nvidia-container-toolkit` | Build host for cluster images; GPU via CDI. See `docs/containers.md` |
| **Music Client** | Feishin | Flatpak or AUR | Jellyfin frontend |
| **Compositor** | picom | `pacman -S picom` | For transparency |
| **Notifications** | dunst | `pacman -S dunst` | |
| **Redshift** | redshift | `pacman -S redshift` | Night mode |

## macOS-Only

| Category | App | Install | Notes |
|----------|-----|---------|-------|
| **WM** | Aerospace | `brew install --cask aerospace` | Tiling WM |
| **Launcher** | Raycast | `brew install --cask raycast` | Spotlight replacement |
| **Key Remap** | Karabiner | `brew install --cask karabiner-elements` | Right Cmd → Hyper |
| **PDF Signatures** | Preview | included | For signing documents |

Full bring-up runbook for the office iMac: `docs/imac-setup.md`
(package set: `Brewfile.work`).

## CLI Tools (Rust-based)

| Tool | Replaces | Install (both) | Command |
|------|----------|----------------|---------|
| ripgrep | grep | `pacman/brew install ripgrep` | `rg` |
| fd | find | `pacman/brew install fd` | `fd` |
| eza | ls | `pacman/brew install eza` | `eza` |
| bat | cat | `pacman/brew install bat` | `bat` |
| bottom | htop | `pacman/brew install bottom` | `btm` |
| zoxide | cd | `pacman/brew install zoxide` | `z` |
| atuin | history | `pacman/brew install atuin` | synced history |
| dust | du | `pacman/brew install dust` | `dust` |
| procs | ps | `pacman/brew install procs` | `procs` |
| sd | sed | `pacman/brew install sd` | `sd` |
| tealdeer | man | `pacman/brew install tealdeer` | `tldr` |
| gitui | — | `pacman/brew install gitui` | git TUI |
| just | make | `pacman/brew install just` | `just` |
| hyperfine | time | `pacman/brew install hyperfine` | benchmarking |
| ouch | tar/zip | `pacman/brew install ouch` | compression |

## Dependencies

| Package | Purpose | Install |
|---------|---------|---------|
| poppler | PDF tools (pdftoppm) | `pacman/brew install poppler` |

## Backup Strategy

**Tool:** Restic + rclone

| Machine | What to backup | Where |
|---------|---------------|-------|
| Homestation | ~/Documents, ~/Projects, ~/Photos, ~/.password-store | External HDD + Cloud |
| MacBook | ~/Documents, ~/Projects, ~/.password-store | SSH to homestation or Cloud |

### Cloud Storage Options

| Service | Space | Cost | Notes |
|---------|-------|------|-------|
| Google One | 5TB | Cancelled - access ends 2026-11-22 | Use via rclone until then |
| Backblaze B2 | Pay per use | $6.95/TB/mo (first 10GB free) | Native Restic support; no minimum retention, free egress to 3x stored |
| Dropbox | 13GB | Free | Too small for backups, file sync only |

### Local Backup (External HDD)

```bash
# Install
pacman -S restic  # or brew install restic

# Init repo on external drive
restic -r /mnt/backup/repo init

# Backup
restic -r /mnt/backup/repo backup ~/Documents ~/Projects

# Restore
restic -r /mnt/backup/repo restore latest --target ~/restore
```

### Cloud Backup via Google Drive (rclone)

```bash
# Configure rclone with Google Drive
rclone config
# Choose: n (new remote)
# Name: gdrive
# Type: drive (Google Drive)
# Follow OAuth prompts

# Test connection
rclone ls gdrive:

# Init Restic repo on Google Drive
restic -r rclone:gdrive:backups/restic-repo init

# Backup to Google Drive
restic -r rclone:gdrive:backups/restic-repo backup ~/Documents ~/Projects

# List snapshots
restic -r rclone:gdrive:backups/restic-repo snapshots
```

### Backblaze B2 (Alternative once Google One ends, 2026-11-22)

```bash
# Configure rclone with B2
rclone config
# Choose: n → name: b2 → type: b2 → enter API keys

# Or use Restic native B2 support
export B2_ACCOUNT_ID="your-account-id"
export B2_ACCOUNT_KEY="your-account-key"
restic -r b2:bucket-name:restic-repo init
```

### Future Task: Consolidate Cloud Storage

Files currently scattered across:
- Google Drive (5TB, access ends 2026-11-22)
- Dropbox (13GB)
- Local machines

TODO: Audit and consolidate using rclone + Syncthing.

## dwm Tags & Window Rules

| Tag | Icon | Apps |
|-----|------|------|
| 1 |  | kitty, tmux |
| 2 |  | Yazi |
| 3 |  | Todoist, Thunderbird |
| 4 | 﫦 | Zotero, Calibre, Sioyek, LibreOffice |
| 5 |  | Zoom, Teams, Slack, Telegram, Signal, Discord, Ferdium |
| 6 |  | GIMP, ART, Rawtherapee, DigiKam |
| 7 | 󰑈 | mpv, Jellyfin Media Player |
| 8 |  | Feishin |
| 9 | 󰖟 | Firefox |

## Keybinding System

- **Linux:** Super (Mod4) via dwm
- **macOS:** Hyper (Cmd+Ctrl+Alt+Shift) via Karabiner → Aerospace
- **Physical key:** Right Cmd/Super on all keyboards

See: `docs/unified-keybinding-design.md`

## Post-Install Tasks

- [x] Set up Syncthing between machines
- [ ] Configure Restic backup schedule
- [ ] Import GPG keys for pass
- [ ] Set Sioyek as Zotero external PDF reader
- [ ] Configure Sioyek SyncTeX for Quarto/nvim
- [ ] Set up Jellyfin media library
- [ ] Configure Atuin sync (see below)

## Atuin Sync

Hosted service (api.atuin.sh). History is encrypted client-side, so the server
only ever holds ciphertext.

**The encryption key is unrecoverable if lost** - capture it the moment it
exists, before anything else.

First machine:

```sh
atuin register -u <username> -e <email>
atuin key | pass insert -m atuin/key    # do this immediately
pass git push
atuin sync
```

Every other machine:

```sh
pass show atuin/key                     # have it ready
atuin login -u <username>               # prompts for password, then the key
atuin sync
```

`atuin sync -f` forces a full re-sync if history looks incomplete. Auto-sync is
on by default, hourly; `sync_frequency = "10m"` in the stowed
`atuin/config.toml` changes it everywhere at once.

**hestia is deliberately not synced.** Encryption keeps the server from reading
anything, but sync would still put personal history on employer hardware and
work commands in a personal account. It runs atuin local-only; `atuin login`
there later is a reversible decision.

## Password Store Notes

### Do not delete the Proton Bridge entry

`pass` contains an entry that looks like junk and is not:

```
docker-credential-helpers/cHJvdG9ubWFpbC9icmlkZ2UtdjMvdXNlcnMvYnJpZGdlLXZhdWx0LWtleQ==
```

Base64-decodes to `protonmail/bridge-v3/users/bridge-vault-key`. Proton Bridge
uses the store as its keychain (`Helper: pass-app` in
`~/.config/protonmail/bridge-v3/keychain.json`) and looks the key up by that
exact path - it is computed by the docker-credential-helpers protocol, not
chosen, so it cannot be renamed. Delete or move it and Bridge loses the key to
its local vault, forcing a Proton re-authentication.

macOS machines are unaffected: Bridge uses the system Keychain there, not pass.

### Why the store has a .gitignore

Bridge writes a throwaway probe entry (`bridge/check`) on every start and
deletes it again. Each write and delete was a `pass` git commit - 90 of the
store's first 421 commits were this churn, and it is a git-conflict generator
when two machines sync. The store's `.gitignore` covers
`docker-credential-helpers/`, which makes `pass`'s `git_add_file()` bail before
committing. Already-tracked files are unaffected, so the vault key still syncs.

`DisableTest: true` in Bridge's `keychain.json` does **not** stop the probe -
tested, it still ran.

## Artix-Specific Notes

- **No systemd** - use runit/OpenRC/s6
- **No Snap** - use Flatpak or AUR instead
- **AUR helper:** `yay` or `paru`

```bash
# Install yay
git clone https://aur.archlinux.org/yay.git
cd yay && makepkg -si
```
