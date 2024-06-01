This page explains the options in arguments and config file.


## Options in Arguments
**Refer to `--help` for accuracy.**

- version
       show version
- log string
    - Specify the log path.
- log-level string
    - logger level [info/debug/trace] 
    - default "info"
- mode string
    - Specify the running mode. 
    - client|server|instant
    - default "instant"
- conf string
    - Specify the config path. 
    - The default value is located in the same directory as the uclipboard application.
- download string
    - Instant mode
    - Specify the file you want to download by file name or file id.
    - Download the latest same name file .
    - You can also specify file id by @id to download the file you want.
    - e.g. -download @123.
- latest
    - Instant mode
    - Download the latest file
- lifetime string
    - Instant mode
    - Specify the file lifetime. -
    - Support unit: s, m, h, d
- push string
    - Instant mode
    - push a new clipboard text to uclipboard server.
- pull
    - Instant mode
    - pull clipboard text from uclipboard server.
- test c
    - componments test flag
    - [ct] 
        - `c`: allow all cors request. 
        - `t`: disable token check 
    - multi-char is allowed. e.g. -test ct
- upload string
    - Instant mode
    - upload what ever file you want.

## Options in Config File
**Refer to `conf.full.toml` for accuracy.**

```toml
token = "" #necessary, modify it for your security!
[client]
server_url = "http://example.com:4533/" #necessary
connect = "http" #todo: specify http or ws connect mode in the fulture
adapter = "wl" #necessary, wl/xc/wc wl: wl-clipboard, xc: xclip, wc: win-clip
interval = 2000 #ms
X_selection = "clipboard" # select the clipboard which you want to copy/paste in xc adapter
[server]
db_path = "./uclipboard.db" 
pull_history_size = 5 # the number of items returned by server in the pull api 
port = 4533 
tmp_path = "./tmp/" #temporary uploaded file path
default_file_life = 300 #seconds, temporary uploaded file life
timer_interval = 60 #seconds, the interval of rubbish cleaner timer
clipboard_history_page_size = 10 # the number of items per page in history api
cache_max_age = 2592000 # satic resource cache time: 30 days
```

