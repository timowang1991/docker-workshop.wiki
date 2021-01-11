## Node Js

* change directory
```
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
```
docker-compose up
```

* verify by opening browser http://localhost:3000