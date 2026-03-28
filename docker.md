# docker.md — Docker Reference

---

## Images

```bash
docker images                          # list local images
docker pull nginx:alpine               # pull an image
docker build -t myapp:1.0 .            # build from Dockerfile in current dir
docker build -t myapp:1.0 -f Dockerfile.prod .   # specify Dockerfile
docker rmi nginx:alpine                # remove an image
docker image prune                     # remove all dangling images
docker image prune -a                  # remove all unused images
```

---

## Containers

```bash
docker run nginx                                    # run a container (foreground)
docker run -d nginx                                 # run detached
docker run -d -p 8080:80 nginx                      # map host:container port
docker run -d --name webserver nginx                # assign a name
docker run -it ubuntu bash                          # interactive shell
docker run --rm ubuntu echo "hello"                 # auto-remove on exit

docker ps                              # running containers
docker ps -a                           # all containers (including stopped)
docker stop webserver                  # graceful stop
docker kill webserver                  # force stop
docker start webserver                 # restart a stopped container
docker rm webserver                    # remove a container
docker rm -f webserver                 # force remove running container
docker container prune                 # remove all stopped containers
```

---

## Interacting with Containers

```bash
docker exec -it webserver bash         # open shell in running container
docker exec webserver ls /var/www      # run a single command
docker logs webserver                  # view logs
docker logs -f webserver               # follow live logs
docker logs --tail 50 webserver        # last 50 lines
docker inspect webserver               # detailed JSON metadata
docker stats                           # live resource usage
docker top webserver                   # processes inside container
```

---

## Volumes

```bash
docker volume create mydata                        # create a named volume
docker volume ls                                   # list volumes
docker volume inspect mydata                       # volume details
docker volume rm mydata                            # remove volume
docker volume prune                                # remove all unused volumes

# mount a named volume
docker run -d -v mydata:/app/data myapp

# bind mount (host directory)
docker run -d -v $(pwd)/data:/app/data myapp

# read-only bind mount
docker run -d -v $(pwd)/config:/etc/config:ro myapp
```

---

## Networking

```bash
docker network ls                                  # list networks
docker network create mynet                        # create a bridge network
docker network inspect mynet                       # inspect a network
docker network rm mynet                            # remove a network

# run container on a custom network
docker run -d --network mynet --name api myapp

# connect a running container to a network
docker network connect mynet webserver

# containers on the same network can reach each other by name
docker exec api curl http://webserver:80
```

---

## Docker Compose

```bash
docker compose up                      # start all services (foreground)
docker compose up -d                   # start detached
docker compose up --build              # rebuild images before starting
docker compose down                    # stop and remove containers
docker compose down -v                 # also remove volumes
docker compose ps                      # list services
docker compose logs -f                 # follow logs for all services
docker compose exec api bash           # shell into a service
docker compose pull                    # pull latest images
```

**Example `docker-compose.yml`**

```yaml
services:
  app:
    build: .
    ports:
      - "8080:8080"
    environment:
      - DB_HOST=db
      - DB_PORT=3306
    depends_on:
      - db
    volumes:
      - .:/app

  db:
    image: mysql:8
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: appdb
    volumes:
      - db_data:/var/lib/mysql

volumes:
  db_data:
```

---

## Dockerfile Reference

```dockerfile
FROM openjdk:21-slim                   # base image

WORKDIR /app                           # set working directory

COPY . .                               # copy source into image

RUN ./mvnw package -DskipTests        # run build command

EXPOSE 8080                            # document the exposed port

ENV SPRING_PROFILES_ACTIVE=prod        # set environment variable

CMD ["java", "-jar", "target/app.jar"] # default run command
```

**Multi-stage build example (reduces final image size)**

```dockerfile
FROM maven:3.9-eclipse-temurin-21 AS builder
WORKDIR /app
COPY . .
RUN mvn package -DskipTests

FROM eclipse-temurin:21-jre-alpine
WORKDIR /app
COPY --from=builder /app/target/app.jar app.jar
CMD ["java", "-jar", "app.jar"]
```

---

## Cleanup

```bash
# remove everything unused (images, containers, networks, build cache)
docker system prune -a

# check disk usage
docker system df
```
