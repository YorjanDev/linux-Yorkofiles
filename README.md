# linux-Yorkofiles

Personal Linux dotfiles and system-tuning notes for my daily **Ubuntu 26.04.1 LTS** setup. I use this repository to keep my workflow reproducible across machines while keeping secrets, API keys, and SSH material strictly out of Git.

> **Security note:** Sensitive files (`.ssh/`, shell history, tokens, and API keys) are intentionally excluded. Placeholder values are used wherever environment variables are referenced.

## Core Stack & Workflow

| Component | Tool / Configuration |
| :--- | :--- |
| **OS** | Ubuntu 26.04.1 LTS |
| **Window Manager** | Niri (scrollable-tiling Wayland compositor) |
| **Shell / UI Layer** | Material Shell *(update label if you use DankMaterialShell or another fork)* |
| **Shell** | `zsh` |
| **Editors** | Neovim (terminal workflow) & Zed (general coding / AI-assisted edits) |
| **CLI Agent** | OpenCode (`opencode`) with local `.AGENTS` context rules |
| **Memory & Power** | `zram-tools` (`zstd`, priority 100), `cpupower` (`performance` governor via `systemd`), `gamemode` |

## Repository Structure

```text
linux-Yorkofiles/
├── niri/          # Niri compositor config (keybinds, outputs, startup rules)
├── nvim/          # Neovim configuration (init.lua, plugins, keymaps)
├── zsh/           # Sanitized .zshrc and shell aliases
├── zed/           # Zed settings.json and keymap.json
├── systemd/       # Custom cpupower service and /etc/gamemode.ini
└── docs/          # Troubleshooting notes and HomeLab overview
``` 
## Quick Setup (Manual Copy)

Clone the repository and copy only the components you need into your local config paths:

git clone git@github.com:YorjanDev/linux-Yorkofiles.git
cd linux-Yorkofiles

# Example: copy Niri, Neovim, and Zed configs
cp -r niri/* ~/.config/niri/
cp -r nvim/* ~/.config/nvim/
cp zed/settings.json ~/.config/zed/settings.json

(For system-level files under /etc/, review each file carefully before copying with sudo.)

## Troubleshooting Notes
Fixing zramswap.service Startup Failure

    Issue: zramswap.service failed to start after reboot.

    Root Cause: Package conflict with zram-config competing for the same ZRAM device.

    Fix: Purged zram-config, rebooted, and verified zramswap stayed active using zstd compression at priority 100.
