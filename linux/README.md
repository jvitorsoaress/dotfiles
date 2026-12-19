# Linux

| Folder | Applies to | Contents |
|---|---|---|
| `common/` | Any distro (also WSL) | `zsh/.zshrc` (Oh My Zsh), `kitty/kitty.conf`, `fastfetch/` (config + logos) |
| `fedora/` | Fedora | `bash/.bashrc` (uses `bat`, `eza`, `fastfetch`, `dnf`) |
| `arch/` | Arch Linux | `pkglist.txt`: explicitly installed packages |
| `mint/` | Linux Mint | `setup.md`: post-install guide (packages, Zsh plugins, VS Code) |

Distro-specific files go in the distro's folder. Anything that works on every distro goes in `common/`.

## Install

Run from the repository root:

```bash
# Shell (pick one)
ln -sf "$PWD/linux/common/zsh/.zshrc" ~/.zshrc        # zsh, any distro
ln -sf "$PWD/linux/fedora/bash/.bashrc" ~/.bashrc     # bash, Fedora

# Git
ln -sf "$PWD/shared/git/.gitconfig" ~/.gitconfig

# Kitty
mkdir -p ~/.config/kitty
ln -sf "$PWD/linux/common/kitty/kitty.conf" ~/.config/kitty/kitty.conf

# Fastfetch (config + logos)
mkdir -p ~/.config
ln -sfn "$PWD/linux/common/fastfetch" ~/.config/fastfetch
```

Arch, reinstalling the package list:

```bash
sudo pacman -S --needed - < linux/arch/pkglist.txt
```

The `.zshrc` needs Oh My Zsh and a few plugins. See `mint/setup.md` for how to install them (the steps work on any distro).
