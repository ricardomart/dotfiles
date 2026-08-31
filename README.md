# dotfiles

Personal configuration files for Linux (Fedora). Managed with a plain git repo.

## Structure

```
dotfiles/
├── .bashrc                              # Bash shell config
├── .gitconfig                           # Git global configuration
├── .claude/
│   └── settings.json                   # Claude Code CLI settings
├── .config/
│   └── redshift/
│       └── redshift.conf               # Redshift color temperature
└── system/                             # System-level files (require sudo to deploy)
    └── etc/
        ├── dnf/
        │   └── dnf.conf                # DNF package manager settings
        ├── udev/
        │   └── rules.d/
        │       └── 51-gcadapter.rules  # udev rule for GameCube controller adapter
        └── X11/
            └── xorg.conf.d/
                ├── 20-amdgpu.conf      # Xorg config for AMD GPUs
                └── 20-intel.conf       # Xorg config for Intel GPUs
```

## Files

### `~/.bashrc`
Bash shell configuration. Sources `/etc/bashrc` for system-wide defaults, adds `~/.local/bin` and `~/bin` to `PATH`, sources drop-ins from `~/.bashrc.d/`, and sets personal aliases.

Notable aliases:
- `dnfu` — `sudo dnf update`
- `ll` — `ls -alFh`

Also initializes [direnv](https://direnv.net/) for per-directory environment variable management.

---

### `~/.gitconfig`
Global Git configuration applied to all repos.

- `user.name` / `user.email` — commit author identity
- `init.defaultBranch main` — new repos default to `main`
- `core.editor vim` — vim used for commit messages
- `pull.rebase true` — `git pull` rebases instead of merging
- `rerere.enabled true` — remembers and reuses conflict resolutions
- `branch.sort -committerdate` — `git branch` lists most-recently-committed first instead of alphabetically
- `tag.sort -v:refname` — `git tag` lists newest version first, using version-aware ordering (`v0.10` above `v0.9`, which plain alphabetical gets wrong)
- `alias.br` — `git branch` with a compact format: current-branch marker, aligned name, relative commit date

`git br` output:
```
  beta-recent          35 hours ago
  alpha-newest         5 days ago
  mid-feature          4 months ago
  zeta-oldest          7 months ago
* main                 8 months ago
```

---

### `~/.claude/settings.json`
Settings for the [Claude Code](https://claude.com/claude-code) CLI.

- `model opus` / `effortLevel high` — default model and reasoning effort
- `permissions.allow` — pre-approved read-only tools and Bash commands (e.g. `cat`, `grep`, `find`, `jq`, `rg`) so they run without prompting
- `enabledPlugins` / `extraKnownMarketplaces` — enables the `token-optimizer` plugin from its GitHub marketplace
- `cleanupPeriodDays 99999` — effectively retains chat transcripts indefinitely
- `editorMode normal` / `tui default` — editor and TUI preferences

---

### `~/.config/redshift/redshift.conf`
Configuration for [Redshift](http://jonls.dk/redshift/), which adjusts screen color temperature based on time of day.

- Day temperature: 5700K
- Night temperature: 4800K
- Transitions: disabled (instant switch)
- Location: manual (Miami, FL area)
- Adjustment method: RandR

---

### `system/etc/dnf/dnf.conf`
Configuration for the DNF package manager. Only the non-default setting is kept; everything else falls back to the values documented in `man dnf.conf`.

- `max_parallel_downloads=6` — raises the concurrent download limit from the default of 3

Deploy with:
```bash
sudo cp system/etc/dnf/dnf.conf /etc/dnf/dnf.conf
```

---

### `system/etc/udev/rules.d/51-gcadapter.rules`
udev rule for the Wii U / Switch GameCube controller adapter (USB ID `057e:0337`). Applies the `uaccess` tag so the logged-in user gets access to the device without root, which is what Dolphin needs to read the adapter directly.

Deploy with:
```bash
sudo cp system/etc/udev/rules.d/51-gcadapter.rules /etc/udev/rules.d/
sudo udevadm control --reload-rules && sudo udevadm trigger
```
The reload only affects devices plugged in afterward — unplug and reconnect the adapter if it was already attached.

---

### `system/etc/X11/xorg.conf.d/20-amdgpu.conf`
Xorg configuration for AMD GPUs. Enables the `amdgpu` driver with `TearFree` to eliminate screen tearing.

---

### `system/etc/X11/xorg.conf.d/20-intel.conf`
Xorg configuration for Intel GPUs. Enables the `intel` driver with `TearFree` to eliminate screen tearing.

Deploy X11 configs with:
```bash
sudo cp system/etc/X11/xorg.conf.d/20-amdgpu.conf /etc/X11/xorg.conf.d/
sudo cp system/etc/X11/xorg.conf.d/20-intel.conf /etc/X11/xorg.conf.d/
```

---

## Deployment

User-space files (anything not under `system/`) should be symlinked or copied to `$HOME`:

```bash
cp .bashrc ~/
cp .gitconfig ~/
cp -r .config/ ~/
```

System files require root and live under `system/` mirroring the real filesystem path from `/`:

```bash
sudo cp system/etc/dnf/dnf.conf /etc/dnf/dnf.conf
sudo cp system/etc/udev/rules.d/51-gcadapter.rules /etc/udev/rules.d/
sudo cp system/etc/X11/xorg.conf.d/20-amdgpu.conf /etc/X11/xorg.conf.d/
sudo cp system/etc/X11/xorg.conf.d/20-intel.conf /etc/X11/xorg.conf.d/
```

The udev rule needs a reload to take effect:
```bash
sudo udevadm control --reload-rules && sudo udevadm trigger
```
