## Node Js

* change directory
```bash
cd /lab2/nodejs
```

* edit file `docker-workshop/lab2/nodejs/docker-compose.yaml`

```yaml
version: "3.6"

services:
  hello-world:
    image: node:14.15-alpine
    ports:
      - "3000:3000"
    volumes:
      - "./:/src"
    working_dir: /src
    entrypoint: sh
    command:
      - -c
      - |
        npm i
        npm run dev
```

* run

```bash
docker compose up
```

* verify by opening browser http://localhost:3000

<br /><br />

## Python

* edit file `docker-workshop/lab2/python/docker-compose.yaml`
```
version: '3'

services:
  hello-world:
    image: python:3.9.14-alpine
    ports:
      - 8000:8000
    volumes:
      - ./:/app
    working_dir: /app
    command:
      - sh
      - -c
      - |
        pip install pipenv
        pipenv install --system
        uvicorn --host 0.0.0.0 --reload main:app
```

* run

```bash
docker compose up
```

* verify by opening browser http://localhost:8000

<br/><br/>

## Java

* change directory

```bash
cd /lab2/java
```

* edit file `docker-workshop/lab2/java/docker-compose.yaml`

```yaml
version: "3.6"

services:
  hello-world:
    container_name: hello-world-java
    image: openjdk:15-jdk-alpine
    ports:
      - "8080:8080"
    volumes:
      - "./:/src"
      - "~/.m2:/root/.m2"
    working_dir: "/src"
    entrypoint: sh
    command:
      - -c
      - sleep infinity
```

* run

```bash
docker compose up
```

* enter the container

```bash
docker exec -it hello-world-java sh
```

* compile and run

```bash
./mvnw spring-boot:run
```

* verify by opening browser http://localhost:8080