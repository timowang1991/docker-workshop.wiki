## Docker command
* check out what commands are supported
```shell
$ docker

Management Commands:
  compose*    Docker Compose (Docker Inc., v2.10.2)
  container   Manage containers
  image       Manage images
  network     Manage networks
  volume      Manage volumes

Commands:
  kill        Kill one or more running containers
  rm          Remove one or more containers
  rmi         Remove one or more images
  run         Run a command in a new container
  stop        Stop one or more running containers
```

## Image
* check out what images you have in your mac
```shell
$ docker images

# or
$ docker image ls

REPOSITORY    TAG             IMAGE ID       CREATED        SIZE
python        3.9.14-alpine   382d8763573a   5 days ago     46.7MB
node          18-alpine       e727d97dd056   6 days ago     164MB
hello-world   latest          46331d942d63   6 months ago   9.14kB
```

## Run
```shell
# creates a container but has nothing to execute inside the container
docker run node:18-alpine
docker run python:3.9.14-alpine
```

```shell
# creates a container and executes something
docker run node:18-alpine node -e "console.log('hello node')"
docker run python:3.9.14-alpine python -c "print('hello python')"
```