## Node Js

* change directory
```bash
cd /lab3/nodejs
```

* edit file `docker-workshop/lab3/nodejs/Dockerfile`

```dockerfile
FROM node:14.15-alpine

WORKDIR /app

COPY package*.json ./

RUN npm i

COPY . .

EXPOSE 3000

CMD npm run start
```

* build
```bash
docker build . -t hello-world-nodejs:latest
```

* run

```bash
docker run -p 3000:3000 hello-world-nodejs:latest
```

* verify by opening browser http://localhost:3000

<br /><br />

## Java

* change directory
```bash
cd /lab3/java
```

* edit file `docker-workshop/lab3/java/Dockerfile`

```dockerfile
FROM openjdk:15-jdk-alpine

COPY . /src

RUN cd /src && \
    ./mvnw package && \
    cp target/*.jar /app.jar

RUN rm -rf /src

EXPOSE 8080

CMD java -jar /app.jar
```

* build
```bash
docker build . -t hello-world-java:latest
```

* run

```bash
docker run -p 8080:8080 hello-world-java:latest
```

* verify by opening browser http://localhost:8080
