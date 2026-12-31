# Lucas Yang's dotfiles

I am using OS Windows 11 and the terminal is Git Bash.

## Files location

- `.gitconfig` => `%USERPROFILE%\.gitconfig`
- `.bash_profile` => `%USERPROFILE%\.bash_profile`
- `.bashrc` => `%USERPROFILE%\.bashrc`
- `.bash_aliases` => `%USERPROFILE%\.bash_aliases`
- `.gnupg/gpg-agent.conf` => `%USERPROFILE%\.gnupg\gpg-agent.conf`
- `mise-config.toml` => `%USERPROFILE%\.config\mise\config.toml`
- `windows-terminal-settings.json` (partial settings config) => `%LOCALAPPDATA%\Packages\Microsoft.WindowsTerminal_8wekyb3d8bbwe\LocalState\settings.json`

## Setup Terminal Wallpaper

To set up terminal wallpaper, run the following commands in Git Bash:

```bash
git clone https://github.com/ycs77/terminal-wallpaper.git
cd terminal-wallpaper
./terminal-wallpaper init
./terminal-wallpaper add manosaba-characters
```

Set up a script to automatically change the terminal wallpaper at startup. Double-click `startup-install.cmd` to run it.
