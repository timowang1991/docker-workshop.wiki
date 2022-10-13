## Setup
* change directory
```
cd lab4/
```

* build image
```
docker build . -t who-are-you
```

## Docker run
* try
```
docker run who-are-you
```

* what went wrong?
  * we forgot to add `-it`
```
docker run -it who-are-you
```

## Docker compose run
* try
```
docker compose up
```

* what went wrong?
  * `docker compose up` does not create any interactive terminal

* try
```shell
# `-it` can be omitted because `-it` is default on for docker compose run
docker compose run -- who-are-you-service
```