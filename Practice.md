This is the best practice of `uclipboard`  (in my opinion).

## Windows Platform
### Autostart uclipboard

**Uclipboard needs to access Windows clipboard and that relates to current user. So starting it after login is a good way in no-terminal mode.**

#### vb script
1. Win+R and input `shell:startup` to open startup folder.
2. Create a new file `uclipboard.vbs` with content
```vb
Createobject("WScript.Shell").Run "X:\\path\\to\\uclipboard.exe --mode client --log X:\\path\\to\\uclipboard.log", 0
```
#### powershell script
1. **TODO**

### Upload/Download binary data
Use WebUI. Because the CLI method is not so suitable for windows operation logic.

## X/Wayland Display Protocol
### Autostart uclipboard
Set autostart in your window manager(e.g. kde or gnome). Because uclipboard needs those display protocol to access clipboard, so start it after WM started completed is a good way.  

## no-GUI platform && Instant Mode

*e.g. access uclipboard on your server or you just want to access uclipboard by terminal*

- Use instant mode to pull/push messages or download/upload files.
- Examples:
    - pull the latest clipboard msg: `./uclipboard --pull`
    - push clipboard msg to all devices: `./uclipboard --push "hello world"`
    - push clipboard msg by reading from stdin: `echo hello world|./uclipboard`
    - upload file: `./uclipboard --upload /path/to/file`
    - download file: `./uclipboard --download [file name]`
    - download latest file: `./uclipboard --latest `
    - download file by id: `./uclipboard --download @[id]`

See [Config page](Config) for more `instant mode` usage.

## Specify the config file and global execute

As you can see from the previous text, you have to specify the config file path to make sure the uclipboard client takes the correct token.

The default config file path is in the directory where uclipboard program exists.(I don't want to save it in ~/ or some user-related path.)

If you want to easily use (don't specify config file path) `instant mode` globally in terminal, I recommend 2 ways:
- save config file in default path.

    write this to your rc file(e.g. `.bashrc` or `.zshrc`)
    ```sh
    alias uclipboard="/path/to/uclipboard"
    ```

    Then you can use `uclipboard` alias to execute uclipboard in instant mode (the default mode is `instant` without `-m` arguments)

    e.g. `uclipboard --push "hello world"`

- Add it's `PWD` to PATH

    Uclipboard will read config file on it's directroy. If you create file (conf file) in `PATH` directory, the `command completion` would complete config file. That's not what I want. So you can move uclipboard program or add it's directory to `PATH`, then specify the arguments to tell uclipboard where is the config file. Finally, create an alias `alias uclipboard="uclipboard --conf /path/to/conf.toml"` and set the db path to an absolute path in `conf.toml`. (not recommend)

- Why not soft link to `PATH` direcotry?

    The implementation of golang makes it easy to obtaion a real path to the location where uclipboard itself is located on Linux. but on Windows it can't obtain the real path. So if you want to directly add a soft link of uclipboard in `PATH` directory. It may read the incorrect config file which is located in `PATH` directory.

See [Config page](Config) for more config details.

## Situation

Now that's my strategy:
- Windows: 
    - autostart by powershell
    - upload file by Web

- Linux with Wayland or Xorg:
    - add autostart script in System Settings
        - Write this script
```bash
#!/bin/bash
/opt/uclipboard/uclipboard --mode client --log /opt/uclipboard/uclipboard.log
```
- save uclipboard-related files in `/opt/uclipboard`.
- execute in instant mode by alias `uclipboard=/opt/uclipboard`
