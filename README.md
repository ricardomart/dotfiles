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
        ├── sysctl.d/
        │   └── 99-local.conf           # Kernel parameter overrides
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

### `system/etc/sysctl.d/99-local.conf`
Kernel parameter overrides loaded by `sysctl` at boot via the `sysctl.d` drop-in mechanism. Overrides values in `/etc/sysctl.conf` without modifying it.

- `vm.swappiness=1` — minimizes swap usage, keeping data in RAM as long as possible

Deploy with:
```bash
sudo cp system/etc/sysctl.d/99-local.conf /etc/sysctl.d/99-local.conf
sudo sysctl --system
```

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
sudo cp system/etc/sysctl.d/99-local.conf /etc/sysctl.d/
sudo cp system/etc/X11/xorg.conf.d/20-amdgpu.conf /etc/X11/xorg.conf.d/
sudo cp system/etc/X11/xorg.conf.d/20-intel.conf /etc/X11/xorg.conf.d/
```
