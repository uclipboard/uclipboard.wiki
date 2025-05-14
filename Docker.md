
# Docker

This page explains how to run a uclipboard server container using Docker.

## Steps

1. **Pull the uclipboard image**

    ```bash
    docker pull djh233/uclipboard:latest
    ```

2. **Prepare a directory to store uclipboard data**

    - Create a directory named `uclipboard` in your desired location.

3. **Add the configuration file**

    - Create a file named `conf.toml` inside the `uclipboard` directory with the following content:

    ```toml
    token = "" # required

    [server.store]
    db_path = "/data/uclipboard.db"
    tmp_path = "/data/tmp"
    ```

    > The default port is `4533`. You may need to configure a proxy for this port if necessary.

4. **Start the uclipboard server**

    ```bash
    docker run -d --restart always --name uclipboard -p 4533:4533 -v $(pwd)/uclipboard:/data djh233/uclipboard:latest
    ```

Alternatively, you can use the `docker-compose.yaml` file below.

## Docker Compose

```yaml
services:
  uclipboard:
    image: djh233/uclipboard:latest
    container_name: uclipboard
    restart: always
    ports:
      - 4533:4533 # If you are using a web server (e.g., nginx, caddy) in a Docker container, you can use a reverse proxy to the container_name in your web server.
    volumes:
      - ./uclipboard:/data
```
