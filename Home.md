Welcome to the uclipboard wiki!

## Supported Platforms
- [x] Windows
- [x] X Display Protocol
- [x] Wayland Display Protocol
- [x] web UI
- [ ] Mac OS X

See [platform page](Platform).

## Install and Start
See [Install page](Install).

## Features 
In addition to synchronization, uclipboard supports *instant mode/operation*. You can access uclipboard data at once in terminal. 
- pull the latest clipboard msg: `./uclipboard --pull`
- push clipboard msg to all devices: `./uclipboard --msg "hello world"`
- push clipboard msg by reading from stdin: `echo hello world|./uclipboard`
- upload file: `./uclipboard --upload /path/to/file`
- download file: `./uclipboard --download [file name]`
- download latest file: `./uclipboard --latest `
- download file by id: `./uclipboard --download @[id]`


## Best Practice
See [Practice page](Config).


## Notice
- In instant mode, you are not allowed to push clipboard cotent with "" (specify `-m ""` argument but in fact it is *empty* string)
- uclipboard only supports TEXT copy/paste,**DO NOT** print any binary file to the stdin of uclipboard. it is undefined behavior. But uclipboard supports upload binary file.  
- There is only `\n` in our db as newline rather than `\r\n`. So win-clip adapter will automaticlly switch them on Windows


## TODOLIST
- [x] Hostname source support
- [x] better error and trace message 
- [x] better status code /better client msg 
- [x] not full cover test of file upload on X11 and Windows 
- [x] test initial situation of DB 
- [x] Authentication
- [x] project icon (Thanks to GitHub `identicon`)
- [x] web integration development && better gmake build
- [x] add version
- [x] long interval when network connection is down and recover the interval after connection recovered
- [x] upload docker container.
- [ ] more strict level debug log and hint
- [ ] history page
- [ ] unit test
