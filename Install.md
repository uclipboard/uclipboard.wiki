## How to Start
### Server Installation
**You can deploy server mode uclipboard by docker, see [Docker page](Docker).**

1. Download this program for your platform(e.g. `linux-amd64`) from [releases page](https://github.com/uclipboard/uclipboard/releases).
2. Write the minimum server config file `conf.toml` in the program directory.

```toml
token = ""  #necessary, modify it for the security!
```

3. Run `server mode` on your server by execute `./uclipboard --mode client`.

### Client Installation
1. Specify and install the clipboard adapter.(See [Platform page](Platform) for details.)
    - Windows: [win-clip](https://github.com/uclipboard/win-clip) (please add it's directory to PATH for executing it anywhere.)
    - Wayland Display Protocol: install `wl-clipboard` by package manager 
    - X Display Protocol: install `xclip` by package manager
2. Download this program for your platform(e.g. `windows-amd64`) from [releases page](https://github.com/uclipboard/uclipboard/releases).

**Uclipboard is detected as a virus by Windows defender.Please add it to Windows defender whitelist. I'm so sad... :-( **

4. Write the minimum client config file `conf.toml` in the program directory.
```toml
token = "" #necessary, modify it for the security!
[client.connect]
url = "http://example:4533/" #necessary
type = "polling" #todo, specify connect mode in the fulture

[client.adapter]
type = "wl" #necessary, specify the adapter method, e.g. "xc" for xclip, "pb" for pbcopy/pbpaste
# X_selection = "clipboard" # select the clipboard which you want to copy/paste in xc mode
# check out `conf.full.toml` for more infomation
```
5. Run `client mode` on your laptop or PC by execute `./uclipboard --mode client`

In default, uclipboard will read the config file in the directory where uclipboard is in. If you want to custom the config file path or make any other modify. See [Config page](Config).

## Best Practice
See [Best practice page](Practice).
