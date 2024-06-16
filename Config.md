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
- test
    - componments test flag
    - [ctf] 
        - `c`: allow all cors request. 
        - `t`: disable token check 
        - `f`: disable frontend
    - multi-char is allowed. e.g. -test ct
- upload string
    - Instant mode
    - upload what ever file you want.

## Options in Config File
**Refer to `conf.full.toml` for accuracy.**
