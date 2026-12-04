# Luciole Scripts

Shortened fork of [CheikhNaro/luciole-scripts](https://github.com/CheikhNaro/luciole-scripts) (from [cfgnunes/nautilus-scripts](https://github.com/cfgnunes/nautilus-scripts)) with reduced functionality. **278 actions** in **13 categories**.

Luciole shows at most 64 scripts, so the installer puts one launcher per category in `~/.local/share/luciole/scripts` and the actions in a hidden folder. It only copies files. It does not install packages. A missing command is printed at install time and again when an action runs; install it yourself.

## Install

```sh
git clone https://github.com/PraiseTheDuck/luciole-scripts.git
cd luciole-scripts
./install.sh                       # group list; Enter installs everything
./install.sh --all                 # every group
./install.sh --group "Open with"   # one group; ids from ./install.sh --list
```

Reopen **Scripts** in Luciole afterward. `./uninstall.sh` removes what this installer added.

Flat mode (`--mode flat`) puts actions directly in the scripts folder and stops at 64. The default categories mode is not capped that way: Luciole only sees one launcher per category.

```text
-l, --list              List categories and groups.
-a, --all               Install every group.
-c, --category NAME     Install every group of one category (repeatable).
-g, --group PATH        Install one group (repeatable). PATH is an id from --list.
-x, --exclude NAME      Exclude a category or group (repeatable).
-m, --mode flat         Install actions directly (no category menus, max 64).
    --lang CODE         Name language: en, fr, or auto (default).
    --dry-run           Preview without installing.
-y, --yes               Skip confirmation.
```
