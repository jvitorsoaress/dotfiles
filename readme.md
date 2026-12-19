# dotfiles

My personal configuration files, organized by environment.

```
shared/        Used on every system
  git/           .gitconfig
  wallpapers/    Wallpapers
linux/         Linux (see linux/README.md)
  common/        Any distro, WSL included: zsh, kitty, fastfetch
  fedora/        Fedora: bash
  arch/          Arch: package list
  mint/          Linux Mint: post-install guide
windows/       Windows and WSL (see windows/README.md)
```

Rule of thumb: if a config works everywhere it goes in `shared/`. If it works on any Linux it goes in `linux/common/`. Otherwise it goes in the folder for its system or distro.

## Usage

```bash
git clone https://github.com/jvitorsoaress/dotfiles.git ~/dotfiles
cd ~/dotfiles
```

Then follow the README of your environment: [linux](linux/README.md) or [windows](windows/README.md).

Edit `shared/git/.gitconfig` with your own name and email before using it.

## Image credits and copyright

The images in `shared/wallpapers/` and `linux/common/fastfetch/logos/` were collected from the internet and are **not my work**. All rights belong to their respective artists and copyright holders. They are included here only for personal use and convenience, with no commercial purpose.

If you are the author or rights holder of any image and want it credited or removed, please [open an issue](https://github.com/jvitorsoaress/dotfiles/issues) and I will remove it promptly.

## License

The configuration files are under the [MIT License](LICENSE). The license does **not** apply to the images listed above, which remain the property of their respective owners.
