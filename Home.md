Welcome to the docker-rlcraft wiki!

To build the image:

```sh
docker build -t irtnog/docker-rlcraft:2.8.2-3 \
    https://github.com/irtnog/docker-rlcraft.git
```

To start the server for the first time in the background:

```sh
docker volume create rlcraft-data-vol
docker run -it --rm \
    --mount source=rlcraft-data-vol,target=/server/world \
    openjdk:8 \
    sh -c "adduser --system --group app; chown -R app:app /server/world"
docker run -d -p 25565:25565 -e EULA=TRUE --name rlcraft \
    --mount source=rlcraft-data-vol,target=/server/world \
    irtnog/docker-rlcraft:2.8.2-3
```

To stop the server:

```sh
docker stop rlcraft
```

To start the server:

```sh
docker start rlcraft
```

Change the [restart policy](https://docs.docker.com/config/containers/start-containers-automatically/) as needed.