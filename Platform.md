# Platform Support

The uclipboard is designed to provide a unified, cross-platform clipboard experience. It supports multiple operating systems for seamless clipboard synchronization.

The following platforms are currently supported for automatic synchronization:

## Windows

**Since this project requires Go version 1.20 or higher, Windows 10 or later is necessary.**

The [win-clip](https://github.com/uclipboard/win-clip) sub-project enables text clipboard management on Windows. It allows you to read from and write to the Windows clipboard in text format via the terminal. A watch mode is available to monitor clipboard changes and execute a command when the clipboard is updated.

## Linux

It is recommended to use glibc version higher than `2.31`.

### Wayland

On **Wayland Display Protocol**, uclipboard uses [wl-clipboard](https://github.com/bugaevc/wl-clipboard) to manage the system clipboard. You can install it using your system's package manager, for example: `sudo apt-get install wl-clipboard` or `sudo dnf install wl-clipboard`.

### X11

For X11, uclipboard uses [xclip](https://github.com/astrand/xclip) to manage the system clipboard. Install it via your package manager as you would for other dependencies.

**Xclip does not support the `persist` connection mode; only `polling` mode is available.**

## macOS

**It is recommended to use macOS version higher than `10.14`.**

The [pbman](https://github.com/uclipboard/pbman) sub-project provides text clipboard management for macOS. It allows you to read from and write to the macOS clipboard in text format from the terminal. A watch mode is also available to monitor clipboard changes and execute a command when updates occur.

## WebUI

uclipboard includes a simple Web UI, thanks to Go's `embed` feature. On platforms not directly supported, you can access the uclipboard service via the web at `http://example.com:4533/`.

**Note:** Currently tested platforms include Windows, Linux/X11, Linux/Wayland, and macOS.

## Instant Mode Usage

If your platform is not listed, you can still use **instant mode** (push/pull messages and download/upload files) via the uclipboard CLI. See the [Best Practice page](Practice) for more details. Or you can contribute your adapter to this project, see the [Contribute page](Contribute) for more details.
