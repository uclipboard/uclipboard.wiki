# uclipboard Wiki

Welcome to the uclipboard wiki!

## Supported Platforms

- [x] Windows 10
- [x] X11 Display Protocol*
- [x] Wayland Display Protocol
- [x] Web UI
- [x] macOS

See the [Platform page](Platform) for more details.

## Installation and Getting Started

Refer to the [Install page](Install) for setup instructions.

## Instant Mode

In addition to synchronization, uclipboard offers *instant mode*, allowing direct access to unified clipboard data in the terminal. For details, see the [Best Practice page](Practice).

## Notices

- Do not share the file URL, as authentication relies solely on the `token` query parameter.
- In instant mode, you cannot push clipboard content as an empty string (`""`). Using `-m ""` specifies an *empty* string.
- uclipboard supports only TEXT copy/paste. **DO NOT** send binary files to uclipboard's stdin—this is undefined behavior. However, uploading binary files is supported.
- Only `\n` is used as a newline in the database, not `\r\n`. The [win-clip](https://github.com/uclipboard/win-clip) adapter automatically converts newlines on Windows.
- In polling mode, if the client timeout is set to a non-zero value and the laptop wakes from sleep, you may see timeout messages even if the network is connected and responsive. Setting the timeout to 0 is recommended to wait for the connection.
- When the screen is locked, `xclip` can still read the clipboard.
- When the screen is locked, the clipboard is cleared in GNOME but remains accessible in KDE.
- Pushing very large clipboard data is not recommended. Please upload large text files instead.
- On Linux/KDE, if you enable uclipboard autostart, it may immediately push the latest clipboard content to the server. This is likely because the KDE Klipper clipboard manager starts after uclipboard and updates the system clipboard. To avoid this, it is recommended to add a short delay (e.g., `sleep` for a few seconds) before starting uclipboard, ensuring Klipper has initialized first.
