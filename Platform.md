Uclipboard is designed for sharing one cross-platform unified clipboard. So uclipboard should supports multiple platforms.

Those platform are currently support automatical sychronizing.

### Windows
The uclipboard sub-project, [win-clip](https://github.com/uclipboard/win-clip) provides Windows text clipboard management, allowing you to read from and write to Windows clipboard in text format from the terminal. 

Download this program and add it's directory to `PATH`. Make sure that you can execute `win-clip` from any directory. 

### Wayland
Uclipboard manages the system clipboard by [wl-clipboard](https://github.com/bugaevc/wl-clipboard) on **Wayland Display Protocol**. You can directly install it by your system package manager. Execute `sudo apt-get install wl-clipboard` or `sudo dnf install wl-clipboard` to install.

### X
Uclipboard manages the system clipboard by [xclip](https://github.com/astrand/xclip) on X Display Protocol. You can directly install it by your system package manager as before.

### Mac OS X
**TODO**

### WebUI
There is a simple webui packed into uclipboard program.(Thanks to golang `embed` feature!) In any other not directly supported platform, you can access the uclipboard service by Web `http://example.com:4533/`.

**Warning: current tested platforms are Windows, Linux/X and Linux/Wayland.**

### Instant Mode Usage
If your platform is not listed. You can still use **instant mode** (push/pull msg and download/upload file) by uclipboard cli. See [Best practice page](Practice).

