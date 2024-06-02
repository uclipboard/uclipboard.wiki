This page explains how to run an uclipboard server container on docker.

## Docker
1. Pull uclipboard container
```bash
docker pull djh233/uclipboard:latest
```
2. Enter a directory to save uclipboard data
3. Create `uclipboard` directory.
4. Add the config file:`conf.toml` in `uclipboard`
```
token = "" # your token, the client token should be same as server token
[server]
db_path = "/data/uclipboard.db" # persistence 
```
5. Start uclipboard server
```bash
docker run -d --restart always --name uclipboard -p 4533:4533 -v $(pwd)/uclipboard:/data djh233/uclipboard:latest
```

## Docker Compose
```yaml
services:
    uclipboard:
    image: djh233/uclipboard:latest
    container_name: uclipboard
    restart: always
    volumes:
        - ./uclipboard:/data
```

