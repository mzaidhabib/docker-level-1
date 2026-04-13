# 🐳 Docker Tasks

A reference guide for managing Docker containers, images, and networks across the Stratos DC environment.


## Task 1 – Install Docker Packages and Start Docker Service

**Objective:** Install `docker-ce` and Docker Compose packages on App Server 2, then start the Docker service.

I SSH'd into App Server 2, updated the repository, and installed the required packages.

```bash
sudo yum install -y yum-utils
sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
sudo yum install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl start docker
sudo systemctl enable docker
```

---

## Task 2 – Deploy Nginx Container on Application Server

**Objective:** On Application Server 1, create a container named `nginx_1` using the `nginx:alpine` image. Ensure the container is in a running state.

I SSH'd into App Server 1 and created the container.

```bash
docker run -d --name nginx_1 nginx:alpine
docker ps  # For confirmation
```

---

## Task 3 – Delete Docker Container

**Objective:** Delete the `kke-container` on App Server 1 in Stratos DC.

I SSH'd into App Server 1. The container was in a running state, so I stopped it first and then deleted it.

```bash
docker stop c91458177114
docker rm c91458177114
```

---

## Task 4 – Copy File to Docker Container

**Objective:** Copy an encrypted file `/tmp/nautilus.txt.gpg` from the Docker host to the `ubuntu_latest` container at `/home/`. Ensure the file is not modified during this operation.

Copying a file from the Docker host to a container is straightforward using `docker cp`.

```bash
docker cp /tmp/nautilus.txt.gpg ubuntu_latest:/home/
docker exec ubuntu_latest ls -l /home/nautilus.txt.gpg  # For confirmation
```

---

## Task 5 – Troubleshoot Docker Container Issue

**Objective:**
- Verify that the container's volume `/usr/local/apache2/htdocs` is correctly mapped to the host's volume `/var/www/html`.
- Confirm that the website is accessible on host port `8085` on App Server 1 via `curl http://localhost:8085/`.

I SSH'd into App Server 1 and first checked the running containers.

```bash
docker ps
```

The `nautilus` container was not in a running state. I then checked whether it was mounted to `/var/www/html`.

```bash
docker inspect nautilus | grep -A 5 "Mounts"
```

The volume mapping was correct. I started the container and verified website access using `curl`.

```bash
docker start nautilus
curl http://localhost:8085/
```

---

## 🏁 Final Test

### 1. Create `debug_3` Container with Custom CMD

On Application Server 3, create a container named `debug_3` using the `ubuntu/apache2:latest` image. Overwrite the default `CMD` with `sleep 1000` and ensure the container is in a running state.

```bash
docker run -d --name debug_3 ubuntu/apache2:latest sleep 1000
```

---

### 2. Create `nginx_3` Container

On Application Server 3, create a container named `nginx_3` using the `nginx:alpine` image and ensure it is in a running state.

```bash
docker run -d --name nginx_3 nginx:alpine
```

---

### 3. Copy File from Container to Docker Host

On App Server 3 in Stratos Datacenter, copy the encrypted file `/tmp/test.txt.gpg` from the `development_3` container to the Docker host at `/tmp/`. Do not modify the file in any way.

```bash
docker cp development_3:/tmp/test.txt.gpg /tmp/
```

---

### 4. Copy File from Docker Host to Container

On App Server 3 in Stratos Datacenter, copy the encrypted file `/tmp/nautilus.txt.gpg` from the Docker host to the `ubuntu_latest` container at `/tmp/` (create the directory if it does not exist). Do not modify the file in any way.

```bash
docker cp /tmp/nautilus.txt.gpg ubuntu_latest:/tmp/
```

---

### 5. Save Docker Image as Archive

On App Server 3 in Stratos Datacenter, save the `nginx:mainline-alpine-slim` image as `nginx.tar` under the `/home` directory.

```bash
sudo docker save -o /home/nginx.tar nginx:mainline-alpine-slim
```

---

### 6. Delete Docker Images

Delete the following images from Application Server 3:

- `alpine:3.18.4`
- `sebp/lighttpd:latest`

```bash
docker images  # Check image IDs
docker rmi <image-ID-of-alpine:3.18.4>
docker rmi <image-ID-of-sebp/lighttpd:latest>
```

> ⚠️ The `sebp/lighttpd:latest` image was in use by a stopped container. I identified the container using the image, removed it first and then deleted the image.

```bash
docker ps -a
docker rm <container-ID>
docker rmi <image-ID-of-sebp/lighttpd:latest>
```

---

### 7. Delete Docker Network

Delete the Docker network named `php-network` from App Server 3 in Stratos Datacenter.

I first listed all available networks, then deleted it using its network ID.

```bash
docker network ls
docker network rm <network-ID>
```

---

### 8. Create a New Docker Network

Create a new network named `mysql-network` using the bridge driver with subnet `182.18.0.0/24` and gateway `182.18.0.1`.

```bash
docker network create -d bridge --subnet=182.18.0.0/24 --gateway=182.18.0.1 mysql-network
```

---

