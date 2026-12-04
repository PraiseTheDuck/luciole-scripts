# Luciole Scripts

Custom actions for the [Luciole](https://github.com/noctalia-dev/luciole) file manager, adapted from [nautilus-scripts](https://github.com/cfgnunes/nautilus-scripts).

**290 actions** in **13 categories** (Archive, Audio & Video, Checksum, Clipboard, Files, Document, Encryption, Image, Links, Network, Open with, Rename, Security).


## DEMO


https://github.com/user-attachments/assets/ea3eaf9a-3a36-4d74-8c65-8a832bca8b9b


## How it works

Luciole only scans the first level of the scripts folder and caps the display at **64 entries**. The installer works around this with a two-level design:

- **13 visible category launchers** in the scripts folder.
- **290 real actions** hidden in `.luciole-actions/` (Luciole ignores hidden names).

Clicking a launcher opens the **Noctalia dmenu picker** (`noctalia dmenu`) listing the actions of that category. It uses the running Noctalia launcher, so there is no extra dialog binary, GTK or Qt dependency.

## Install

```sh
git clone https://github.com/PraiseTheDuck/luciole-scripts.git
cd luciole-scripts
./install.sh          # all 13 categories
./install.sh --recommended   # curated set (62 actions)
```

Then reopen **Scripts** in Luciole (or restart it).

### Options

```text
-l, --list              List categories and groups.
-r, --recommended       Install the default curated set.
-c, --category NAME     Install one category (repeatable).
-g, --group PATH        Install one group (repeatable).
-x, --exclude NAME      Exclude a category or group (repeatable).
-m, --mode flat         Install actions directly (no category menus, max 64).
    --lang CODE         Force language: en, fr, or auto (default).
    --dry-run           Preview without installing.
-y, --yes               Skip confirmation.
```

## Uninstall

```sh
./uninstall.sh          # remove only what was installed
./uninstall.sh --purge  # remove the entire scripts folder
```

## Requirements

- **Luciole**
- **Noctalia** running (the category menus use `noctalia dmenu`)
- `bash`, coreutils, `grep`, `sed`
- `zenity` or `yad` only for actions that open a file picker or progress dialog

`./install.sh` only copies the selected actions. It does not install packages. If a basic command is missing, the installer prints its name and continues.

Each action checks the commands it needs when it runs. If any are missing, it shows the whole list and stops. Install those programs yourself. When the system package manager is apt-get, dnf, pacman, zypper, or xbps-install, the list also names the matching package.

## Add your own action

Drop an executable script (with a `#!/…` shebang, not writable by group/others, no leading dot) into `~/.local/share/luciole/scripts/`. It will appear next to the category launchers and is never touched by reinstall/uninstall.

## Credits

Based on [cfgnunes/nautilus-scripts](https://github.com/cfgnunes/nautilus-scripts) — MIT License.
