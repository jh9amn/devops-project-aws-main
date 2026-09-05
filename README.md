# Day 1 - DevOps Hands-on

## Topics Covered

* AWS EC2
* SSH
* Docker Installation
* Docker Compose
* Git and GitHub
* EC2 Disk Volume Expansion
* Microservices
* Dockerfile
* Docker Image
* Docker Container
* Go Application Containerization
* Multi-stage Docker Build

---

## 1. Connect to EC2

From Git Bash:

```bash
cd /c/Users/amank/Downloads/

ssh -i devops-demo.pem ubuntu@13.201.18.12
```

---

## 2. Install Docker

Docker installation guide:

https://docs.docker.com/engine/install/ubuntu/

After installing Docker, add the `ubuntu` user to the Docker group:

```bash
sudo usermod -aG docker ubuntu
```

Logout and login again.

Verify Docker:

```bash
docker ps
docker images
```

---

## 3. Clone Project Repository

Clone the project:

```bash
git clone https://github.com/iam-veeramalla/ultimate-devops-project-demo.git
```

Go to the project directory:

```bash
cd ultimate-devops-project-demo
```

Start the application:

```bash
docker compose up
```

Check disk usage:

```bash
df -h
```

---

## 4. Increase EC2 Volume

Check the current disk and partitions:

```bash
df -h
lsblk
```

Install the required package:

```bash
sudo apt install cloud-guest-utils
```

Expand the partition:

```bash
sudo growpart /dev/nvme0n1 1
```

Verify:

```bash
lsblk
df -h
```

Resize the filesystem:

```bash
sudo resize2fs /dev/nvme0n1p1
```

Verify the new disk size:

```bash
df -h
```

Start Docker Compose in detached mode:

```bash
docker compose up -d
```

Application:

http://65.0.75.123:8080/

---

# 5. Microservice Containerization

Basic containerization process:

```text
Application
    |
    v
Dockerfile
    |
    v
Docker Image
    |
    v
Docker Container
```

The microservices worked with during Day 1:

* Product Catalog - Go
* Ad Service - Java
* Recommendation - Python
* Payment Service

Day 1 hands-on focused on the **Product Catalog Service**.

---

# 6. Product Catalog Service

Navigate to the service:

```bash
cd src/product-catalog
```

Reference README:

https://github.com/jh9amn/ultimate-devops-project-demo/blob/main/src/product-catalog/README.md

Set the Product Catalog port:

```bash
export PRODUCT_CATALOG_PORT=<unique-port>
```

Install Go:

```bash
sudo apt install golang-go
```

Build the Go application:

```bash
go build -o product-catalog .
```

Check the files:

```bash
ls -ltr
```

Run the application:

```bash
./product-catalog
```

---

# 7. Create Dockerfile

The existing Dockerfile was removed to create one manually.

```bash
rm -rf Dockerfile
```

Check the directory:

```bash
ls
```

Check Git status:

```bash
git status
```

Remove the previously created binary:

```bash
rm -rf product-catalog
```

Create a new Dockerfile:

```bash
vim Dockerfile
```

Dockerfile:

```dockerfile
FROM golang:1.22-alpine AS builder

WORKDIR /usr/src/app

COPY . .

RUN go mod download

RUN go build -o product-catalog ./

FROM alpine AS release

WORKDIR /usr/src/app

COPY ./products ./products
COPY --from=builder /usr/src/app/product-catalog ./

ENV PRODUCT_CATALOG_PORT=8088

ENTRYPOINT ["./product-catalog"]
```

---

# 8. Build Docker Image

Build version 1:

```bash
docker build -t jh9amn/product-catalog:v1 .
```

Check the image:

```bash
docker images | grep jh9amn
```

Run the container:

```bash
docker run jh9amn/product-catalog:v1
```

---

# 9. Create Version 2

Build another version:

```bash
docker build -t jh9amn/product-catalog:v2 .
```

Run version 2:

```bash
docker run jh9amn/product-catalog:v2
```

Check images:

```bash
docker images | grep jh9amn
```

---

# Day 1 Summary

```text
AWS EC2
   |
   v
SSH into EC2
   |
   v
Install Docker
   |
   v
Clone GitHub Repository
   |
   v
Run Application using Docker Compose
   |
   v
Increase EC2 Disk Volume
   |
   v
Understand Microservice Containerization
   |
   v
Product Catalog (Go)
   |
   v
Create Dockerfile
   |
   v
Build Docker Image
   |
   v
Run Docker Container
   |
   v
Create Image Versions (v1, v2)
```

## Day 1 Key Learning

The main practical learning was understanding the flow:

```text
Source Code
    ↓
Dockerfile
    ↓
docker build
    ↓
Docker Image
    ↓
docker run
    ↓
Docker Container
```
