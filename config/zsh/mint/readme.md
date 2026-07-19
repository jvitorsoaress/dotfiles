# How to Setup

This guide helps you set up your system after installing Linux Mint. Follow these steps to configure your environment and install essential tools.

## 1. Update System

```bash
sudo apt update && sudo apt upgrade -y
```

## 2. Install Essential Packages

```bash
sudo apt install -y git curl build-essential vim
```

## 3. Restore Dotfiles

Clone this repository and set up the dotfiles.

## 4. Install Additional Software

- [ ] Browser (Chrome)
- [ ] Code editor (VS Code)
- [ ] Terminal plugins (see below)
- [ ] Other tools...

----

# Zsh Plugins Setup (Oh My Zsh)

If you see errors like:

- `[oh-my-zsh] plugin 'zsh-autosuggestions' not found`
- `[oh-my-zsh] plugin 'zsh-syntax-highlighting' not found`
- `[oh-my-zsh] plugin 'fast-syntax-highlighting' not found`
- `[oh-my-zsh] plugin 'zsh-autocomplete' not found`

It means Oh My Zsh is trying to load plugins that haven't been installed yet.

## Quick Fix

1. Navigate to the custom plugins directory:

    ```bash
    cd ~/.oh-my-zsh/custom/plugins
    ```

    If the directory doesn't exist, create it:

    ```bash
    mkdir -p ~/.oh-my-zsh/custom/plugins
    ```

2. Clone the required plugins:

    ```bash
    git clone https://github.com/zsh-users/zsh-autosuggestions
    git clone https://github.com/zsh-users/zsh-syntax-highlighting
    git clone https://github.com/zdharma-continuum/fast-syntax-highlighting
    git clone https://github.com/marlonrichert/zsh-autocomplete
    ```

3. Make sure your `.zshrc` includes the plugins:

    ```zsh
    plugins=(
      git
      zsh-autosuggestions
      zsh-syntax-highlighting
      fast-syntax-highlighting
      zsh-autocomplete
    )
    ```

4. Optionally, source syntax highlighting manually at the end of `.zshrc`:

    ```zsh
    source ~/.oh-my-zsh/custom/plugins/zsh-syntax-highlighting/zsh-syntax-highlighting.zsh
    ```

5. Apply changes:

    ```bash
    source ~/.zshrc
    ```

## How to Install Visual Studio Code (VS Code) on Linux Mint

Follow the steps below to install Visual Studio Code using the official Microsoft repository:

1. Update your system packages:

    ```bash
    sudo apt update
    sudo apt upgrade -y
    ```

2. Install the required dependencies:

    ```bash
    sudo apt install -y software-properties-common apt-transport-https wget
    ```

3. Add the Microsoft GPG key:

    ```bash
    wget -qO- https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > microsoft.gpg
    sudo install -o root -g root -m 644 microsoft.gpg /usr/share/keyrings/
    rm microsoft.gpg
    ```

4. Add the VS Code repository:

    ```bash
    echo "deb [arch=amd64 signed-by=/usr/share/keyrings/microsoft.gpg] https://packages.microsoft.com/repos/code stable main" | sudo tee /etc/apt/sources.list.d/vscode.list
    ```

5. Update the package list and install VS Code:

    ```bash
    sudo apt update
    sudo apt install -y code
    ```

6. Launch VS Code from the terminal:

    ```bash
    code
    ```