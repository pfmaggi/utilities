# ADB Multi-Display Screenshot Tool

A robust, fail-safe Bash utility for capturing screenshots from multiple
connected Android devices simultaneously. It automatically detects all active
displays (including external or virtual displays) and saves them with
timestamped filenames.

## Features

* **Multi-Device Support:** Iterates through all connected and authorized
  devices.
* **Multi-Display Support:** Automatically detects Display IDs (e.g.,
  Foldables, External Monitors) via `SurfaceFlinger`.
* **Binary Safety:** Uses `adb exec-out` to prevent image corruption often
  caused by shell line-ending conversion.
* **Robust Error Handling:** Skips offline devices, validates write
  permissions, and ensures 0-byte files are not left behind.
* **Custom Output:** Supports specifying a custom output directory (creates
  it if it doesn't exist).

## Prerequisites

* **Bash 4.0+** (MacOS users may need to upgrade via `brew install bash`).
* **ADB (Android Debug Bridge)** installed and in your system `$PATH`.
* Connect your Android device(s) and ensure USB Debugging is authorized.

## Installation

1.  Download the script `adb-multicap`.
2.  Make it executable:
    ```bash
    chmod +x adb-multicap
    ```
3.  (Optional) Move it to your path to run it from anywhere:
    ```bash
    mv adb-multicap /usr/local/bin/adb-multicap
    ```

## Usage

### Basic Usage
Captures screenshots from all devices to the current directory.
```bash
./adb-multicap

```

### Specify Output Directory

Captures screenshots to a specific folder. The script will create the folder if it does not exist.

```bash
./adb-multicap -o ~/Pictures/AndroidScreenshots

```

### Verbose Mode

Enables debug logging to troubleshoot connection or display detection issues.

```bash
./adb-multicap -v

```

### Help

Prints the help menu.

```bash
./adb-multicap --help

```

## Autocompletion

The repository includes an autocompletion file that can be used with this
utility: `adb-multicap.completion`.

### Where to put it?

- **User-specific (No root needed):** Copy and rename the file here:
  `~/.local/share/bash-completion/completions/adb-multicap` (You may need
  to create this directory structure if it doesn't exist).

- **System-wide (Requires root):** Copy and rename it here:
  `/etc/bash_completion.d/adb-multicap` (or
  `/usr/share/bash-completion/completions/adb-multicap` on some newer
  distros).

## Troubleshooting

* **"Error: This script requires Bash 4.0 or newer"**: You are likely on macOS
  using the default system Bash. Install a newer version: `brew install bash`,
  then run with `bash ./adb-multicap.sh` or update your shebang.
* **Empty files**: If images are created but empty, ensure the device screen
  is on and not in a secure state (like a banking app) that prevents
  screenshots.
* **Permission Denied**: If using a custom output folder, ensure your user has
  write permissions to that directory.

## License

MIT License

Copyright (c) 2026 Pietro F. Maggi

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.



# ADB Multi-Display Screenshot Tool

A robust, fail-safe Bash utility for capturing screenshots from multiple connected Android devices simultaneously. It automatically detects all active displays (including external or virtual displays) and saves them with timestamped filenames.

## Features

* **Multi-Device Support:** Iterates through all connected and authorized devices.
* **Multi-Display Support:** Automatically detects Display IDs (e.g., Foldables, External Monitors) via `SurfaceFlinger`.
* **Binary Safety:** Uses `adb exec-out` to prevent image corruption often caused by shell line-ending conversion.
* **Robust Error Handling:** Skips offline devices, validates write permissions, and ensures 0-byte files are not left behind.
* **Custom Output:** Supports specifying a custom output directory (creates it if it doesn't exist).

## Prerequisites

* **Bash 4.0+** (MacOS users may need to upgrade via `brew install bash`).
* **ADB (Android Debug Bridge)** installed and in your system `$PATH`.
* Connect your Android device(s) and ensure USB Debugging is authorized.

## Installation

1.  Download the script `adb-multicap.sh`.
2.  Make it executable:
    ```bash
    chmod +x adb-multicap.sh
    ```

## Usage

### Basic Usage
Captures screenshots from all devices to the current directory.
```bash
./adb-multicap.sh

## License

MIT License

Copyright (c) 2026 Pietro F. Maggi

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
