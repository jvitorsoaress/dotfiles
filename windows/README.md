# Windows and WSL

Configs for Windows and for the WSL integration.

Suggested layout:

| Folder | Contents | Location on the system |
|---|---|---|
| `powershell/` | `Microsoft.PowerShell_profile.ps1` | `$PROFILE` |
| `terminal/` | Windows Terminal `settings.json` | `%LOCALAPPDATA%\Packages\Microsoft.WindowsTerminal_8wekyb3d8bbwe\LocalState\` |
| `wsl/` | `.wslconfig` (WSL VM settings) | `%USERPROFILE%\.wslconfig` |
| `wsl/` | `wsl.conf` (settings inside the distro) | `/etc/wsl.conf` |

Inside WSL the system is Linux, so the shell, Git and fastfetch configs come from `linux/common/` and `shared/`. See `linux/README.md`.
