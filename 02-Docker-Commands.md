# Docker Commands Cheat Sheet

## 1. Introduction

This document contains commonly used Docker commands for managing images, containers, networks, and volumes.

## 2. Docker Version and Information

```bash
docker --version
docker version
docker info
```

## 3. Docker Image Commands

```bash
docker images
docker pull nginx
docker image ls
docker rmi nginx
```

## 4. Docker Container Commands

```bash
docker ps
docker ps -a
docker run -d --name my-nginx -p 8080:80 nginx
docker stop my-nginx
docker start my-nginx
docker restart my-nginx
docker rm my-nginx
```

## 5. Docker Logs and Inspection

```bash
docker logs my-nginx
docker inspect my-nginx
docker stats
```

## 6. Docker Networking

```bash
docker network ls
docker network inspect bridge
```

## 7. Docker Volumes

```bash
docker volume ls
docker volume create my-volume
docker volume inspect my-volume
```

## 8. Practical Test

Run an Nginx container and access it through:

http://localhost:8080

## 9. Conclusion

This document provides a reference for commonly used Docker commands in practical DevOps activities.

**Note:** Commands should be tested in your own lab environment before using them in production.
