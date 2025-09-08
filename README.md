# Anaconda Installation Script

This script automates the installation of **Anaconda Python Distribution** on Linux systems.

## What This Script Does

The script performs the following tasks:

1. **System Update**: Updates package lists and upgrades existing packages
2. **Curl Installation**: Installs curl via snap for downloading files
3. **Anaconda Download**: Downloads the Anaconda installer (if not already present)
4. **Anaconda Installation**: Installs Anaconda in silent mode to `~/anaconda3`
5. **Shell Configuration**: Configures your `~/.bashrc` to initialize conda automatically
6. **Verification**: Verifies the Anaconda installation

## Prerequisites

- **Operating System**: Linux (Ubuntu/Debian-based systems)
- **Permissions**: sudo access required for system package installation
- **Internet Connection**: Required to download Anaconda installer
- **Disk Space**: At least 6GB free space for Anaconda installation

## Usage

### Quick Start

1. Make the script executable:
   ```bash
   chmod +x install.sh
   ```

2. Run the script:
   ```bash
   ./install.sh
   ```

### What Gets Installed

- **Anaconda Python 3**: Complete Python data science platform
  - Location: `~/anaconda3`
  - Includes: Python, conda package manager, Jupyter, pandas, numpy, and 250+ packages
- **curl**: Command-line tool for downloading files (installed via snap)

## After Installation

### Using Anaconda

After installation, you'll need to restart your terminal or run:
```bash
source ~/.bashrc
```

### Clean Installation

If you need to reinstall Anaconda:
```bash
# Remove existing installation
rm -rf ~/anaconda3
# Remove conda configuration from ~/.bashrc (manual edit required)
# Re-run the script
```

## Script Features

- **Idempotent**: Safe to run multiple times
- **Silent Installation**: No manual input required during Anaconda setup
- **Error Handling**: Script stops on errors (`set -euo pipefail`)
- **Smart Downloads**: Skips download if installer already exists

## File Structure

```
script/
├── install.sh     # Main installation script
└── README.md      # This documentation
```

## License

This installation script is provided as-is for educational and convenience purposes.
