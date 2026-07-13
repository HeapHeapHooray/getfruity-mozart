# 🎻 getfruity-mozart

`getfruity-mozart` is [getfruity](https://github.com/HeapHeapHooray/getfruity) on steroids! It automates the setup of a project-based Wine prefix using `cheapwine` and packages a custom collection of (free and paid) plugins.

This repository contains the `mozart.sh` script, which automatically bootstraps the entire runtime environment, downloads the installers, and configures everything (including applying the [EDIROL Orchestral registry patch](https://github.com/HeapHeapHooray/edirol-orchestral-patch)).

---

## 🚀 Features

- **Automated Dependency Bootstrapping**: Automatically installs `uv` (if missing) and uses it to manage tools like `cheapwine` and `gdown`.
- **System Package Management**: Installs required host dependencies (`wine`, `cabextract`, `unzip`, `p7zip`, `unrar`, `wget`, `curl`) across Ubuntu/Debian (`apt`), Fedora (`dnf`), Arch Linux (`pacman`), and macOS (`brew`).
- **Core Applications & Plugins Setup**:
  - **FL Studio** (via official installer).
  - **Copycat** (via GitHub release).
  - **EDIROL Orchestral VST** (automatically downloaded from Google Drive using `gdown` and extracted).
- **Wine Prefix Optimization**: Configures the prefix using the `kron4ek` runner, enables `latencyflex` for lower audio latency, and installs essential winetricks (`corefonts`, `webview2`).
- **Orchestral VST Fix**: Locates the VST assets inside the Wine prefix and automatically applies the registry patch so it correctly resolves its data file paths (`param.dat`, indices, options).
- **Desktop Export**: Registers FL Studio inside `cheapwine` and exports it to your Linux desktop applications menu.

---

## 🛠️ Usage

To initialize the environment, download the assets, and perform the full setup:

```bash
chmod +x mozart.sh
./mozart.sh
```

### Script Execution Flow:
1. Installs/updates `uv`, `cheapwine`, and `gdown`.
2. Installs host system packages (`wine`, `unzip`, `unrar`, etc.).
3. Downloads installers into `/tmp/`.
4. Initializes a project-based Wine prefix under `.cheapwine/`.
5. Runs the installers in the prefix context.
6. Applies the registry patch for EDIROL Orchestral.
7. Registers and exports FL Studio.

---

## 📂 Project Structure

- `mozart.sh`: Main installer and setup coordinator.
- `distillery.json`: The `cheapwine` project configuration file (created automatically during init).
- `.cheapwine/`: The isolated Wine prefix containing all installed Windows apps and registry settings.
