# Basics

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

<br/><br/>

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

* remove docker image
```shell
docker image rm node:18-alpine

# or
docker rmi node:18-alpine
```

<br/><br/>

## Run
* create a container

```shell
# creates a container but has nothing to execute inside the container
docker run node:18-alpine
docker run python:3.9.14-alpine
```

* create a container with purpose
```shell
# creates a container and executes something
docker run node:18-alpine node -e "console.log('hello node')"
docker run python:3.9.14-alpine python -c "print('hello python')"
```

<br/><br/>

## Container

* lists container
```shell
# returns nothing because there is no running containers
docker container ls

# or
docker ps
```

* lists running and exited containers
```shell
$ docker container ls -a

CONTAINER ID   IMAGE                  COMMAND                  CREATED          STATUS                      PORTS     NAMES
66d0b44b69db   python:3.9.14-alpine   "python -c 'print('h…"   5 minutes ago    Exited (0) 5 minutes ago              eager_borg
b8d9b4eed938   python:3.9.14-alpine   "python3"                27 minutes ago   Exited (0) 27 minutes ago             bold_rhodes
206a32541ae4   node:18-alpine         "docker-entrypoint.s…"   32 minutes ago   Exited (0) 32 minutes ago             wonderful_wescoff
66a7bd08193c   node:18-alpine         "docker-entrypoint.s…"   35 minutes ago   Exited (0) 35 minutes ago             clever_almeida
```

* restart the exited containers
```shell
$ docker start -ia wonderful_wescoff
hello node

$ docker start -ia eager_borg
hello python
```

* remove exited containers
```shell
docker container rm clever_almeida

# or
docker rm clever_almeida

# or remove all
docker container prune
```

* stop running containers
```shell
docker container stop clever_almeida

# or
docker stop clever_almeida
```

* kill running containers
```shell
docker container kill clever_almeida

# or
docker kill clever_almeida
```

<br/><br/><br/><br/>

# Advanced

## Interact with docker container

* `run` a container from image
```shell
docker run -it node:18-alpine sh
docker run -it python:3.9.14-alpine sh
```

* `exec` a running container
```shell
docker run -it node:18-alpine sleep infinity
docker run -it python:3.9.14-alpine sleep infinity

docker ps # get the container name
docker exec -it <container_name> sh
```

## Remove container after exit
* use `--rm` option
```shell
docker run -it --rm node:18-alpine echo hi
```