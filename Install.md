# Getting Started

## Server Installation

**You can deploy uclipboard in server mode using Docker. See the [Docker page](Docker) for details.**

1. Download the appropriate version for your platform (e.g., `linux-amd64`) from the [releases page](https://github.com/uclipboard/uclipboard/releases).
    **Currently, due to CGO requirements, only the `linux-amd64` version on the releases page supports server mode.**

2. Create a minimal server configuration file named `conf.toml` in the program directory:

     ```toml
     token = ""  # Required. Change this for security!
     ```

3. Start the server mode by running: `./uclipboard --mode server`

## Client Installation

1. Download the appropriate version for your platform (e.g., `windows-amd64`) from the [releases page](https://github.com/uclipboard/uclipboard/releases).
    **Note: uclipboard may be flagged as a virus by Windows Defender. Please add it to the Defender whitelist.**

2. Install the required clipboard adapter (see the [Platform page](Platform) for details):
     - Windows: [win-clip](https://github.com/uclipboard/win-clip)
     - Wayland: Install `wl-clipboard` via your package manager
     - X11: Install `xclip` via your package manager
     - macOS: [pbman](https://github.com/uclipboard/pbman)

     You can place the adapter executable in the same directory as uclipboard for convenience. The uclipboard support execute adapter from it's directory.

3. Create a minimal client configuration file named `conf.toml` in the program directory:

     ```toml
     token = "" # Required. Change this for security!
     [client.connect]
     url = "http://example:4533/" # Required
     type = "persist" # Connection mode: "polling" or "persist". Only X11/xclip does not support "persist".

     [client.adapter]
     type = "wl" # Required. Adapter type: "xc" for xclip, "wc" for win-clip, "wl" for wl-clipboard, "pbm" for macOS pbman.
     # X_selection = "clipboard" # Clipboard selection for "xc" adapter.
     ```

    See `conf.full.toml` for more information.

4. Start the client mode on your laptop or PC by running: `uclipboard --mode client`

    By default, uclipboard loads the configuration file from its current directory. To use a custom configuration file or view additional options, run `uclipboard --help`.

5. Refer to the [Practice page](Practice) for best practices, such as configuring auto-start on Windows.
