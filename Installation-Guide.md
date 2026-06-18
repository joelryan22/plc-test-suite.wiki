# Installation Guide

This guide walks you through installing PLC Test Suite on your system.

## System Requirements

### Hardware
- **Computer**: Any modern Windows, Mac, or Linux PC
- **RAM**: 4GB minimum, 8GB recommended
- **Disk Space**: 500MB for Python + dependencies
- **Network**: Ethernet connection to PLC network

### Software
- **Python**: Version 3.8 or higher
- **Operating System**: 
  - Windows 10/11
  - macOS 10.14+
  - Linux (Ubuntu 20.04+, or equivalent)
- **PLC**: Allen-Bradley CompactLogix or ControlLogix with EtherNet/IP

### Network Requirements
- PLC must have EtherNet/IP enabled
- Your computer must be on same network as PLC (or routable)
- No firewall blocking ports 44818 (EtherNet/IP)
- PLC IP address must be known

## Installation Methods

Choose the method that best fits your situation:

### Method 1: Install from GitHub (Recommended)

**Best for:** Regular use, automatic updates, team environments

**Steps:**

1. **Install Python** (if not already installed)
   
   **Windows:**
   - Download from [python.org](https://www.python.org/downloads/)
   - Run installer
   - ✅ Check "Add Python to PATH"
   - Click "Install Now"
   
   **Mac:**
   ```bash
   # Using Homebrew (recommended)
   brew install python@3.11
   
   # Or download from python.org
   ```
   
   **Linux:**
   ```bash
   sudo apt update
   sudo apt install python3 python3-pip
   ```

2. **Verify Python installation**
   
   Open terminal/command prompt:
   ```bash
   python --version
   # Should show: Python 3.8.x or higher
   
   pip --version
   # Should show pip version
   ```
   
   **Note:** On some systems, use `python3` and `pip3` instead of `python` and `pip`.

3. **Install PLC Test Suite**
   
   ```bash
   pip install git+https://github.com/joelryan22/plc-test-suite.git
   ```
   
   This installs the package and all dependencies automatically.

4. **Launch the application**
   
   ```bash
   plc-test-suite
   ```
   
   The GUI should open!

### Method 2: Local Development Installation

**Best for:** Contributing to development, customizing the tool

**Steps:**

1. **Install Git** (if not already installed)
   
   **Windows:** Download from [git-scm.com](https://git-scm.com/)
   
   **Mac:** 
   ```bash
   brew install git
   ```
   
   **Linux:**
   ```bash
   sudo apt install git
   ```

2. **Clone the repository**
   
   ```bash
   cd ~/Documents  # Or wherever you keep projects
   git clone https://github.com/joelryan22/plc-test-suite.git
   cd plc-test-suite
   ```

3. **Create virtual environment** (recommended)
   
   ```bash
   python -m venv venv
   ```

4. **Activate virtual environment**
   
   **Windows:**
   ```bash
   venv\Scripts\activate
   ```
   
   **Mac/Linux:**
   ```bash
   source venv/bin/activate
   ```
   
   Your prompt should change to show `(venv)`.

5. **Install in editable mode**
   
   ```bash
   pip install -e .
   ```
   
   The `-e` flag means "editable" - changes to code take effect immediately.

6. **Launch the application**
   
   ```bash
   plc-test-suite
   ```

### Method 3: Standalone Executable (Coming Soon)

**Best for:** Non-technical users, no Python installation needed

**Steps:**

1. Download `PLC-Test-Suite.exe` from [Releases](https://github.com/yourusername/plc-test-suite/releases)
2. Double-click to run
3. No installation required!

**Note:** Windows may show security warning on first run - click "More info" → "Run anyway"

## Updating

### If Installed from GitHub (Method 1)

```bash
pip install --upgrade git+https://github.com/joelryan22/plc-test-suite.git
```

### If Using Local Development (Method 2)

```bash
cd plc-test-suite
git pull
pip install -e .
```

## Uninstalling

### If Installed from GitHub

```bash
pip uninstall plc-test-suite
```

### If Using Local Development

```bash
pip uninstall plc-test-suite
# Then delete the folder if desired
```

## Troubleshooting Installation

### "python: command not found"

**Problem:** Python not in system PATH

**Solution:**
- **Windows:** Reinstall Python, check "Add to PATH"
- **Mac/Linux:** Use `python3` instead of `python`
- Verify with: `which python` or `where python`

### "pip: command not found"

**Problem:** pip not installed or not in PATH

**Solution:**
```bash
# Download get-pip.py
curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py

# Install pip
python get-pip.py
```

### "Microsoft Visual C++ 14.0 or greater is required" (Windows)

**Problem:** Missing C++ build tools (needed for some dependencies)

**Solution:**
- Download [Visual Studio Build Tools](https://visualstudio.microsoft.com/downloads/)
- Install "Desktop development with C++"
- Restart and try installation again

### "ImportError: No module named PyQt6" (or `PyQt6.Qsci` / `jedi`)

**Problem:** Dependencies didn't install

**Solution:**
```bash
pip install PyQt6 PyQt6-QScintilla jedi pycomm3
```

`PyQt6-QScintilla` powers the script editor and `jedi` provides hover help — both
are required for the Simulation Modules tab.

### "Permission denied" errors

**Problem:** Installing to system Python without admin rights

**Solution:**
- Use `--user` flag: `pip install --user ...`
- Or use virtual environment (recommended)

### Application won't start

**Check these:**

1. **Verify installation:**
   ```bash
   pip show plc-test-suite
   ```
   Should show package info.

2. **Try running directly:**
   ```bash
   python -m plc_test_suite.main
   ```

3. **Check for errors:**
   Look at error message - often indicates missing dependency

4. **Reinstall:**
   ```bash
   pip uninstall plc-test-suite
   pip install git+https://github.com/joelryan22/plc-test-suite.git
   ```

### PyQt6 GUI issues on Linux

**Problem:** Missing Qt platform plugin

**Solution:**
```bash
sudo apt-get install libxcb-xinerama0 libxcb-cursor0
```

## Network Configuration

### Finding Your PLC IP Address

**In Studio 5000:**
1. Go online with PLC
2. Controller Properties → General tab
3. Note IP address

**Using RSLinx:**
1. Communications → RSWho
2. Find your PLC
3. Note IP address

**Common ranges:**
- `192.168.1.x`
- `192.168.0.x`
- `10.0.0.x`

### Testing Connectivity

Before using the tool, verify network access:

**Windows:**
```bash
ping 192.168.1.10
```

**Expected result:** Replies from PLC

**If timeout:**
- Check physical connection
- Verify IP address is correct
- Check firewall settings
- Ensure on same subnet

### Firewall Configuration

**Windows Firewall:**
1. Windows Security → Firewall & network protection
2. Allow an app through firewall
3. Add Python (if needed)

**Corporate Firewall:**
- May need IT to open port 44818
- Explain: EtherNet/IP communication to PLC

## IDE Setup (Optional)

### Visual Studio Code

**For editing simulation scripts:**

1. Install [VS Code](https://code.visualstudio.com/)
2. Install Python extension
3. Open module `.simmod` files
4. Get syntax highlighting and IntelliSense

**Recommended extensions:**
- Python
- Pylance
- Better Comments

### PyCharm

**For development:**

1. Install [PyCharm Community](https://www.jetbrains.com/pycharm/)
2. Open `plc-test-suite` folder
3. Configure Python interpreter to use venv
4. Full debugging support

## Verification

After installation, verify everything works:

### 1. Application Launches

```bash
plc-test-suite
```

**Expected:** GUI window opens

### 2. Can Connect to PLC

1. Enter PLC IP address
2. Click "Connect"
3. Status turns green

### 3. Can Load Tags

1. Go to Tag Browser tab
2. Click "Load Tags from PLC"
3. Tags appear in tree

### 4. Can Read/Write

1. Go to Quick Write tab
2. Write a test value
3. Check in Tag Monitor

**If all work:** ✅ Installation successful!

## Getting Help

**Installation Issues:**
- Check [Common Issues](Common-Issues) wiki page
- Search [existing issues](https://github.com/yourusername/plc-test-suite/issues)
- Create new issue with error details

**Include in bug report:**
- Operating system and version
- Python version (`python --version`)
- Full error message
- Steps to reproduce

## Next Steps

Once installed:

1. Read the [Quick Start Tutorial](Quick-Start-Tutorial)
2. Connect to a test PLC
3. Try the Tag Browser
4. Create your first simulation module

---

**Next:** [Quick Start Tutorial](Quick-Start-Tutorial) | **Back to:** [Home](Home)
