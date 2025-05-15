# Best Practices

**Uclipboard requires access to the clipboard, which is user-specific. It is recommended to start uclipboard after user login, preferably in no-terminal mode.**

## Windows Platform

### Autostart uclipboard on Windows

You can use Task Scheduler and PowerShell to start the clipboard client automatically when a specific user logs in.

If you start uclipboard directly from Task Scheduler, a terminal window will remain open on your desktop. To run uclipboard silently, use a PowerShell script.

1. Download the [PowerShell startup script](https://github.com/uclipboard/uclipboard/blob/master/script/uclipboardStartup.ps1) to any location.
2. Open Task Scheduler.
3. Create a basic task.
4. Enter a preferred name for the task.
5. Set the trigger to "When I log on" for the current user.
6. Set the action to "Start a program".
7. For "Program/script", enter `powershell.exe`.
    - For "Add arguments", enter: `-NonInteractive -WindowStyle Hidden -File <path-to-your-PowerShell-script>`

This setup will ensure uclipboard starts automatically and runs silently after you log in.

### Uploading/Downloading Binary Data

Use the WebUI for uploading and downloading binary data, as the CLI method is less suitable for typical Windows workflows.

## X11/Wayland

### Autostart uclipboard on X11/Wayland

Configure autostart in your window manager (e.g., KDE or GNOME). Since uclipboard relies on the display protocol to access the clipboard, starting it after the window manager has fully loaded is recommended.

## macOS Platform

### Autostart uclipboard with launchd on macOS

Download the `uclipboard` binary to a directory, for example `/opt/uclipboard/`. Then, download the `uclipboard.plist` file from the [uclipboard repository](https://github.com/uclipboard/uclipboard/blob/master/script/uclipboard.plist). Move the `.plist` file to `~/Library/LaunchAgents/`. The next time you log in to macOS, `uclipboard` will start automatically and run silently.

If you place `uclipboard` in a different directory, edit the `uclipboard.plist` file to update the path accordingly.

## No-GUI Platforms & Instant Mode

*For example, accessing uclipboard on a server or using only the terminal.*

- Use instant mode to pull/push messages or upload/download files.
- Examples:
  - Pull the latest clipboard message: `uclipboard --pull`
  - Push a clipboard message: `uclipboard --push "hello world"`
  - Push a clipboard message from stdin: `echo hello world | uclipboard`
  - Upload a file: `uclipboard --upload /path/to/file`
  - Download a file: `uclipboard --download <file name>`
  - Download the latest file: `uclipboard --latest`
  - Download a file by ID: `uclipboard --download @<id>`

## Installing Clipboard Adapters in the uclipboard Directory

Uclipboard can run adapter executables placed directly in its own directory. You do not need to add these adapters to your system PATH—just put them alongside the `uclipboard` binary. For example, if `uclipboard` is at `/opt/uclipboard/uclipboard`, place adapters like `pbman` or `win-clip` in the same directory (e.g., `/opt/uclipboard/pbman` or `/opt/uclipboard/win-clip`). If an adapter is not found in the uclipboard directory, uclipboard will then search for it in the system PATH as usual. This approach keeps your system PATH clean and avoids unnecessary clutter.
