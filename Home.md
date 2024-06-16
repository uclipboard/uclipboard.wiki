Welcome to the uclipboard wiki!

## Synchronize-supported Platforms
- [x] Windows
- [x] X Display Protocol
- [x] Wayland Display Protocol
- [x] web UI
- [ ] Mac OS X

See [Platform page](Platform).

## Install and Start
See [Install page](Install).

## Instant Mode
In addition to synchronization, uclipboard supports *instant mode/operation*. You can access uclipboard data at once in terminal. See [Best practice page](Practice)

## Notice
- Do not share the file url, because the only authentication method is `token` query.
- In instant mode, you are not allowed to push clipboard cotent with "" (in fact, specify `-m ""` argument means *empty* string)
- uclipboard only supports TEXT copy/paste,**DO NOT** print any binary file to the stdin of uclipboard. it is undefined behavior. But uclipboard supports upload binary file.  
- There is only `\n` in our db as newline rather than `\r\n`. So win-clip adapter will automaticlly switch them on Windows
- When the client timeout config is set to non-0 value and the laptop is woken up from sleep, even if the network is connected and accessible with low latency, it may still print timeout-like messages. Therefore, it is recommended to set the timeout to 0 to wait for the connection.
- When screen is locking, xclip still has the ability to read clipboard.
- When screen is locking, the clipboard would be cleared in gnome rather than inaccessible in KDE.
- Pushing too large clipboard data is not recommend, instead, please upload a big text file.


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
- [x] custom file expire time
- [x] Save binary file with @id in clipboard table
- [x] more strict level debug log and hint
- [x] test in locked scrren and wake situcation
- [x] history page
- [x] watching frontend and backend update && auto build
- [x] maxmium clipboard message limit and truncation
- [x] whitespace copy test
- [x] max record support
- [ ] file metadata fetch api
- [x] Add watch mode to win-clip sub-project
    - [ ] get ready for v1.0.0 watching mode
    - [ ] xclip doesn't support, rollback to polling
- [ ] file upload minio support
- [ ] share file API or better access control?
- [ ] search text?
- [ ] unit test

- [ ] v2.0.0 copy/paste pictures support
