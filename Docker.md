# Docker

Alternatively to starting the server using a `jar`, it is possible to run the server in a docker container. Automatic builds are released to the [GitHub Container Registry](https://github.com/schlunzis/Kurtama/pkgs/container/kurtama%2Fserver) every time there is a merge into the `develop` or `main` branch. 

This provided image can be used to create a `docker-compose.yml` file to start the server. By default the drivers for `h2` (for development and testing) and `postgresql` are included.


```yaml
services:
  kurtama-server:
    image: ghcr.io/schlunzis/kurtama/server:v0.0.1-alpha-20240806122353 # does not support postgresql yet
    ports:
      - "8007:8007"
    environment:
      SPRING_PROFILES_ACTIVE: prod
      SPRING_DATASOURCE_URL: jdbc:postgresql://kurtama-db:5432/kurtama
      SPRING_DATASOURCE_USERNAME: kurtama
      SPRING_DATASOURCE_PASSWORD: kurtama
    depends_on:
      - kurtama-db
    networks:
      - kurtama-network
  kurtama-db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: kurtama
      POSTGRES_PASSWORD: kurtama
      POSTGRES_DB: kurtama
    networks:
      - kurtama-network

networks:
  kurtama-network:
```

>  [!WARNING]
> Please make sure to change the credentials!


## Interacting with the docker container

Starting the container is as easy as running:
```bash
docker compose up
```


In case you want to access the container and see the files in the system, you may do so by performing the following
command:

```bash
docker compose exec kurtama-server /bin/sh
```

To access the application logs you can run the following command:

```bash
docker compose exec kurtama-server tail -f /opt/kurtama/logs/server.log
```

> [!Note]
> `server.log` does only contain the explicit server logs. Logs from dependencies are not written to this file.

To see the whole log output you need to run the following command:

```bash
docker compose logs -f kurtama-server
```

## Building

Instead of pulling the image from the container registry, you may also build the image yourself with the provided `Dockerfile`. To do so, you can simply place the provided `docker-compose.yml` file in the root directory of the repository and replace the part 
```yml
...
  image: ghcr.io/schlunzis/kurtama/server:...
...
```

with 

```yml
...
  build: 
    .
...
```
 
Then you build and run the container with the command
```bash
docker compose up --build kurtama-server
```

> [!NOTE]
> Building the docker image requires `buildkit` to be enabled.

If no profile is selected, the server defaults to use the builtin `h2` database. We strongly recommend to use the `prod` environment for permanent use.