# ClipSync

**ClipSync** is a simple bash script to synchronize the clipboard across various X11 and Wayland displays on a Linux system. This script is especially useful if you are running multiple X server sessions or using Xpra/VNC and want the clipboard to stay synchronized everywhere.

## What is this code for?
The script monitors changes in the `clipboard` (regular copy-paste) and `primary` selection (highlighted text) across all active displays. If text changes on one display, the script automatically copies it to all other detected displays.

## Software to be installed
To run this script, you need the following tools:
1.  **xclip**: Required to access the clipboard on X11 systems.
    *   Installation (Ubuntu/Debian): `sudo apt install xclip`
    *   Installation (Arch Linux): `sudo pacman -S xclip`
2.  **wl-clipboard** (Optional, for Wayland): Required if you want synchronization to work with Wayland sessions.
    *   Installation (Ubuntu/Debian): `sudo apt install wl-clipboard`
    *   Installation (Arch Linux): `sudo pacman -S wl-clipboard`

## How to use

### 1. Give Execution Permission
Before running, make sure the script has execution permissions:
```bash
chmod +x clipsync
```

### 2. Running the Script
There are several ways to run this script:

*   **Run in background (Daemon):**
    Simply run without options, the script will automatically run as a daemon.
    ```bash
    ./clipsync
    ```
*   **Run in foreground:**
    Use the `-f` option if you want to see the output or for debugging.
    ```bash
    ./clipsync -f
    ```
*   **Stop the script:**
    To stop the background synchronization process:
    ```bash
    ./clipsync -s
    ```
*   **Help:**
    To see all available options:
    ```bash
    ./clipsync -h
    ```