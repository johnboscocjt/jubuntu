# Jubuntu

**An opinionated developer setup for Ubuntu LTS by [johnboscocjt](https://github.com/johnboscocjt)**

Jubuntu is a standalone, Omakub-style installer for Ubuntu. One command gives you a dark GNOME desktop, zsh + Starship + Atuin, Kitty terminal, Laravel-ready PHP/database stack, and preconfigured VS Code + Cursor.

This is the **standalone repository**. Jubuntu is also available inside the [jbubuntu](https://github.com/johnboscocjt/jbubuntu) monorepo — install from either repo.

---

## Install

### One-liner from this repo (recommended)

```bash
wget -qO- https://raw.githubusercontent.com/johnboscocjt/jubuntu/main/install | bash
```

Or with curl:

```bash
curl -fsSL https://raw.githubusercontent.com/johnboscocjt/jubuntu/main/install | bash
```

### One-liner from jbubuntu monorepo

```bash
wget -qO- https://raw.githubusercontent.com/johnboscocjt/jbubuntu/main/jubuntu/install | bash
```

### Git clone (developers)

```bash
git clone https://github.com/johnboscocjt/jubuntu.git
cd jubuntu
./setup.sh
```

After install, `~/jubuntu` symlinks to the installed folder for quick access.

---

## Requirements

| Requirement | Notes |
|-------------|-------|
| **Ubuntu 24.04+ or 26.04 LTS** | Tested on LTS releases |
| **GNOME desktop** | Extensions, dconf, and themes need GNOME |
| **Internet** | Downloads packages, Flatpaks, Snaps, and runtimes |
| **sudo** | System packages and services |

---

## What you get

| Area | Details |
|------|---------|
| **Desktop** | Dark GNOME, 17 extensions, Nemo default, WhiteSur-ready |
| **Terminal** | Kitty + Warp, zsh, Oh My Zsh, Starship, Atuin |
| **IDEs** | VS Code + Cursor extensions and settings |
| **Web stack** | Apache, PHP-FPM, MariaDB, PostgreSQL, Redis |
| **CLI** | lsd, bat, htop, nala, jq, fastfetch |
| **Apps** | Full Flatpak (37) + Snap (14) manifests |
| **Services** | MariaDB, PostgreSQL, Redis, Apache, PHP-FPM, auto-cpufreq |

---

## After install

1. **GitHub CLI:** `gh auth login -h github.com`
2. **GNOME config** (if dconf failed during setup):
   ```bash
   ~/jubuntu/../scripts/apply-gnome-config.sh
   # or from clone dir:
   ./scripts/apply-gnome-config.sh
   ```
3. **WhiteSur theme** (optional):
   ```bash
   git clone https://github.com/vinceliuice/WhiteSur-gtk-theme.git
   cd WhiteSur-gtk-theme && ./install.sh -t all
   ```
4. **Manual `/opt` apps:** [`docs/manual-installs.md`](docs/manual-installs.md)
5. **SSH/GPG/2FA:** [`config/dev-environment/credentials/RESTORE.md`](config/dev-environment/credentials/RESTORE.md)
6. **First Laravel project:** [`docs/projects/laravel.md`](docs/projects/laravel.md)

---

## CLI

After install, `jubuntu` is available in `~/.local/bin`:

```bash
jubuntu doctor    # Check tools, services, symlink
jubuntu update    # Pull latest and re-run setup
jubuntu config    # Print repo paths
```

---

## Standalone vs jbubuntu monorepo

| | **This repo (`jubuntu`)** | **jbubuntu monorepo** |
|---|---------------------------|------------------------|
| **Install URL** | `.../jubuntu/main/install` | `.../jbubuntu/main/jubuntu/install` |
| **Clone path** | `git clone .../jubuntu.git` | `git clone .../jbubuntu.git` → `jubuntu/` |
| **Also includes** | Jubuntu only | Personal backup restore (`./setup.sh` at root) |
| **Configs** | Same `config/`, `dotfiles/`, `data/`, `scripts/` | Shared — kept in sync |

Pick whichever repo fits your workflow. Both run the same installer.

---

## Docs

- [Application inventory](apps/README.md)
- [GitHub workflow](docs/github/README.md)
- [Project setup (Laravel, Node, Django)](docs/projects/README.md)
- [Find anything on your system](docs/how-to-find-stuff.md)

---

## Trust model

The one-liner downloads and executes shell scripts from GitHub. Review [`install`](install), [`install.sh`](install.sh), and [`setup.sh`](setup.sh) before running. Prefer git clone if you want to inspect everything first.

---

## License

Personal backup configs adapted for public use; use at your own risk on your own machines.
