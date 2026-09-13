# DevOps Hands-on Project

Practical DevOps hands-on covering AWS, Docker, Terraform, networking, and EKS.

## Table of Contents

* [Day 1 — AWS EC2, Docker and Go Containerization](#day-1--aws-ec2-docker-and-go-containerization)

  * [Connect to AWS EC2](#1-connect-to-aws-ec2)
  * [Install Docker](#2-install-docker)
  * [Clone Project](#3-clone-the-project)
  * [Docker Compose](#4-docker-compose)
  * [Increase EC2 Volume](#6-increase-ec2-disk-volume)
  * [Microservice Containerization](#8-microservice-containerization)
  * [Product Catalog — Go](#9-product-catalog--go)
  * [Create Dockerfile](#10-create-dockerfile-for-go)
  * [Build and Run Docker Image](#11-build-and-run-go-image)

* [Day 2 — Java Application Containerization](#day-2--java-application-containerization)

  * [Java Installation](#2-install-java-21)
  * [Gradle](#4-gradle-wrapper)
  * [Build Java Application](#5-build-java-application)
  * [Configure Ad Service](#6-configure-ad-service)

* [Day 3 — Java and Python Containerization](#day-3--java-and-python-containerization)

  * [Containerize Java Ad Service](#part-1--containerize-java-ad-service)
  * [Containerize Python Recommendation Service](#part-2--python-recommendation-service)
  * [Docker Init](#part-3--docker-init)
  * [Rust Shipping Service](#part-4--docker-init)
  * [Push Images to Docker Hub](#part-5--push-docker-images-to-docker-hub)
  * [AWS CLI](#part-6--aws-cli-configuration)
  * [Terraform State and Locking](#part-7--terraform-state-and-state-locking)
  * [Terraform Backend](#day-3--terraform-backend)

* [Day 4 — VPC and EKS](#day-4--vpc-and-eks)

  * [VPC](#1-vpc)
  * [Public Subnet](#2-public-subnet)
  * [Private Subnet](#3-private-subnet)
  * [Internet Gateway](#4-internet-gateway)
  * [NAT Gateway](#5-nat-gateway)
  * [Route Table](#6-route-table)
  * [EKS Architecture](#7-eks-architecture)
  * [Control Plane](#8-control-plane)
  * [Data Plane](#9-data-plane)
  * [Worker Node](#10-worker-node)
  * [IAM Architecture](#11-eks-iam-architecture)
  * [Terraform Modules](#12-terraform-modules)
  * [Terraform Commands](#13-terraform-commands)
  * [Overall Architecture](#day-4-overall-architecture)

* [Day 1 to Day 4 Learning Flow](#day-1-to-day-4-learning-flow)

* [Key Concepts](#key-concepts-learned)

---

# Day 1 — AWS EC2, Docker and Go Containerization

## 1. Connect to AWS EC2

```bash
cd /c/Users/amank/Downloads/

ssh -i devops-demo.pem ubuntu@13.233.118.165
```

### What is SSH?

SSH stands for Secure Shell. It is used to securely connect to and control a remote Linux server.

### Why?

The application is running on an AWS EC2 instance, so SSH is used to access the server from the local machine.

---

## 2. Install Docker

Docker installation guide:

https://docs.docker.com/engine/install/ubuntu/

```bash
sudo usermod -aG docker ubuntu
```

Log out and log in again.

Verify:

```bash
docker ps
docker images
```

### Why?

Adding the `ubuntu` user to the Docker group allows Docker commands to be executed without writing `sudo` every time.

---

## 3. Clone the Project

```bash
git clone https://github.com/iam-veeramalla/ultimate-devops-project-demo.git
```

### Why?

The application source code is stored in GitHub and needs to be available on the EC2 instance.

---

## 4. Docker Compose

```bash
docker compose up
```

### What?

Docker Compose is used to run multiple containers as one application.

### Why?

The project contains multiple microservices that need to communicate with each other.

---

## 5. Check Disk Space

```bash
df -h
```

`df -h` displays filesystem disk usage in a human-readable format.

---

## 6. Increase EC2 Disk Volume

Check:

```bash
df -h
lsblk
```

Install:

```bash
sudo apt install cloud-guest-utils
```

Expand partition:

```bash
sudo growpart /dev/nvme0n1 1
```

Verify:

```bash
lsblk
df -h
```

Resize filesystem:

```bash
sudo resize2fs /dev/nvme0n1p1
```

Verify:

```bash
df -h
```

Start Compose in background:

```bash
docker compose up -d
```

### Why are multiple steps required?

Increasing an AWS EBS volume does not automatically expand the partition and filesystem.

```text
EBS Volume
    |
    v
Partition
    |
    v
Filesystem
```

Therefore:

```text
AWS Volume
    |
    v
growpart
    |
    v
Partition
    |
    v
resize2fs
    |
    v
Filesystem
```

---

## 7. Application

```text
http://65.0.75.123:8080/
```

---

## 8. Microservice Containerization

Basic process:

```text
Source Code
    |
    v
Dockerfile
    |
    v
docker build
    |
    v
Docker Image
    |
    v
docker run
    |
    v
Docker Container
```

---

## 9. Product Catalog — Go

The Product Catalog service is written in Go.

Reference:

https://github.com/jh9amn/ultimate-devops-project-demo/blob/main/src/product-catalog/README.md

```bash
cd src/product-catalog

export PRODUCT_CATALOG_PORT=<unique-port>

sudo apt install golang-go

go build -o product-catalog .

ls -ltr

./product-catalog
```

### What is `go build`?

It compiles the Go source code into an executable binary.

---

## 10. Create Dockerfile for Go

Remove existing Dockerfile:

```bash
rm -rf Dockerfile
```

Remove generated binary:

```bash
rm -rf product-catalog
```

Create Dockerfile:

```bash
vim Dockerfile
```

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

### Why use two stages?

This is a multi-stage Docker build.

The first stage contains the Go compiler and builds the application.

The second stage contains only what is required to run the application.

```text
Builder
golang:1.22-alpine
      |
      | Build
      v
Binary
      |
      v
Runtime
alpine
```

This helps reduce the final image size.

---

## 11. Build and Run Go Image

```bash
docker build -t jh9amn/product-catalog:v1 .
```

Run:

```bash
docker run jh9amn/product-catalog:v1
```

Check:

```bash
docker images | grep jh9amn
```

Build another version:

```bash
docker build -t jh9amn/product-catalog:v2 .
docker run jh9amn/product-catalog:v2
```

### Why use tags?

Tags allow different versions of the same Docker image to be maintained.

```text
product-catalog:v1
product-catalog:v2
product-catalog:v3
```

---

# Day 2 — Java Application Containerization

## 1. Navigate to Ad Service

```bash
cd src/ad
```

The Ad Service is written in Java.

---

## 2. Check Java

```bash
java --version
```

---

## 3. Install Java 21

```bash
sudo apt update
sudo apt install -y openjdk-21-jdk-headless
```

### What is OpenJDK?

OpenJDK is an open-source implementation of Java.

---

## 4. Gradle Wrapper

```bash
./gradlew
```

If permission is denied:

```bash
chmod +x ./gradlew
```

Then:

```bash
./gradlew
```

### What is Gradle?

Gradle is a build automation tool used to build Java applications.

### What is `gradlew`?

`gradlew` is the Gradle Wrapper. It allows the project to use its configured Gradle version.

---

## 5. Build Java Application

```bash
./gradlew installDist
```

Check:

```bash
ls -ltr

ls -ltr ./build/install/opentelemetry-demo-ad/bin/Ad

ls -ltr ./build/install/opentelemetry-demo-ad/bin
```

### What does `installDist` do?

It builds the application and creates a runnable application distribution.

---

## 6. Configure Ad Service

```bash
export AD_PORT=9099
```

```bash
export FEATURE_FLAG_GRPC_SERVICE_ADDR=featureflagservice:50053
```

Run:

```bash
./build/install/opentelemetry-demo-ad/bin/Ad
```

### Why environment variables?

They allow application configuration to be changed without modifying the source code.

---

# Day 3 — Java and Python Containerization

## Part 1 — Containerize Java Ad Service

Create Dockerfile:

```bash
vim Dockerfile
```

```dockerfile
FROM eclipse-temurin:21-jdk AS builder

WORKDIR /usr/src/app/

COPY gradlew* settings.gradle* build.gradle .
COPY ./gradle ./gradle

RUN chmod +x ./gradlew
RUN ./gradlew
RUN ./gradlew downloadRepos

COPY . .
COPY ./pb ./proto

RUN chmod +x ./gradlew
RUN ./gradlew installDist -PprotoSourceDir=./proto


FROM eclipse-temurin:21-jre

WORKDIR /usr/src/app/

COPY --from=builder /usr/src/app/ ./

ENV AD_PORT=9099

ENTRYPOINT ["./build/install/opentelemetry-demo-ad/bin/Ad"]
```

### Why JDK in builder and JRE in runtime?

JDK contains development tools required to build the application.

JRE is sufficient to run the Java application.

Therefore, the final image can avoid unnecessary build tools.

Build:

```bash
docker build -t jh9amn/adservice:v1 .
```

Run:

```bash
docker run jh9amn/adservice:v1
```

---

# Part 2 — Containerize Python Recommendation Service

Navigate:

```bash
cd /ultimate-devops-project-demo/src/recommendation
```

Remove existing Dockerfile:

```bash
rm -rf Dockerfile
```

Create:

```bash
vim Dockerfile
```

```dockerfile
FROM python:3.12-slim-bookworm AS base

WORKDIR /usr/src/app

COPY requirements.txt ./

RUN pip install --upgrade pip
RUN pip install -r requirements.txt

COPY . .

ENTRYPOINT ["python", "recommendation_server.py"]
```

Build:

```bash
docker build -t jh9amn/recommendationservice:v1 .
```

Run:

```bash
docker run jh9amn/recommendationservice:v1
```

### Why copy `requirements.txt` first?

Docker uses layers. Dependencies can be cached and reused when only application source code changes.

---

# Part 3 — Docker Init

For local projects:

```bash
docker init
```

On Git Bash/Windows:

```bash
winpty docker init
```

Build:

```bash
docker build .
```

### What is `docker init`?

It generates Docker configuration files that provide a starting point for containerizing an application.

---

# Part 4 — Rust Shipping Service

The Shipping Service was containerized locally using the same general process:

```text
Rust Source Code
       |
       v
Dockerfile
       |
       v
docker build
       |
       v
Docker Image
       |
       v
Docker Container
```

---

# Part 5 — Push Docker Images to Docker Hub

Login:

```bash
docker login docker.io
```

Check images:

```bash
docker images | grep jh9amn
```

Push Product Catalog:

```bash
docker push jh9amn/product-catalog:v2
```

or:

```bash
docker push docker.io/jh9amn/product-catalog:v2
```

Push Ad Service:

```bash
docker push docker.io/jh9amn/adservice:v1
```

Push Recommendation Service:

```bash
docker push docker.io/jh9amn/recommendationservice:v1
```

### What is Docker Hub?

Docker Hub is a container image registry.

```text
Docker Build
     |
     v
Docker Image
     |
     | docker push
     v
Docker Hub
     |
     | docker pull
     v
Another Machine
```

---

# Part 6 — AWS CLI Configuration

Check AWS configuration:

```bash
ls ~/.aws/
```

### Why AWS CLI?

AWS CLI allows AWS resources to be managed from the command line.

---

# Part 7 — Terraform State and State Locking

Terraform uses a state file to track infrastructure.

```text
Terraform
    |
    v
State
    |
    +-- S3
    |
    +-- State Locking
```

### Terraform State

Terraform state keeps information about resources managed by Terraform.

### Why remote state?

A remote state allows multiple users or environments to work with the same infrastructure state.

### Why state locking?

State locking prevents multiple Terraform operations from modifying the same state at the same time.

---

# Day 3 — Terraform Backend

Directory:

```text
backend/
└── main.tf
```

Example:

```hcl
provider "aws" {
  region = "us-west-2"
}

resource "aws_s3_bucket" "example" {
  bucket = "demo-jh9amn-terraform-eks-state-s3-bucket"

  lifecycle {
    prevent_destroy = false
  }
}

resource "aws_dynamodb_table" "basic-dynamodb-table" {
  name         = "terraform-eks-state-locks"
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "LockID"

  attribute {
    name = "LockID"
    type = "S"
  }
}
```

Initialize:

```bash
terraform init
```

Create resources:

```bash
terraform apply
```

### Why S3?

S3 can store Terraform state centrally.

### Why DynamoDB?

DynamoDB was used here for Terraform state locking so that concurrent Terraform operations do not modify the same state simultaneously.

---

# Day 4 — VPC and EKS

Day 4 focuses on AWS networking and creating an EKS cluster using Terraform.

Reference:

https://github.com/jh9amn/eks

Navigate:

```bash
cd /e/eks
```

Check files:

```bash
ls -ltr
```

---

# 1. VPC

VPC stands for **Virtual Private Cloud**.

It provides an isolated virtual network inside AWS.

A VPC can contain:

* Subnets
* Route Tables
* Internet Gateway
* NAT Gateway
* Security-related networking components

---

# 2. Public Subnet

A public subnet has a route that allows traffic to an Internet Gateway.

```text
Internet
    |
    v
Internet Gateway
    |
    v
Public Subnet
```

### Why?

Resources that require direct public internet connectivity can be placed in public subnets.

---

# 3. Private Subnet

A private subnet does not have a direct route to the Internet Gateway for internet access.

For outbound internet access, traffic can go through a NAT Gateway.

```text
Private Subnet
      |
      v
NAT Gateway
      |
      v
Internet Gateway
      |
      v
Internet
```

### Why?

Private subnets are useful for workloads that should not be directly exposed to the internet.

---

# 4. Internet Gateway

An Internet Gateway, or IGW, connects a VPC to the internet when the appropriate routes and addressing are configured.

```text
VPC
 |
 v
Internet Gateway
 |
 v
Internet
```

---

# 5. NAT Gateway

NAT stands for **Network Address Translation**.

A NAT Gateway allows resources in private subnets to initiate outbound internet connections.

```text
Private Resource
      |
      v
NAT Gateway
      |
      v
Internet Gateway
      |
      v
Internet
```

### Why?

An EKS worker node in a private subnet may need to download container images or packages without being directly exposed to inbound internet traffic.

---

# 6. Route Table

A route table contains rules that determine where network traffic should be sent.

Example:

```text
Destination      Target
0.0.0.0/0        Internet Gateway
```

or:

```text
Destination      Target
0.0.0.0/0        NAT Gateway
```

### Why?

Route tables control how traffic moves between subnets, gateways, and other network destinations.

---

# 7. EKS Architecture

EKS stands for **Amazon Elastic Kubernetes Service**.

It is AWS's managed Kubernetes service.

```text
EKS Cluster
    |
    +--------------------+
    |                    |
    v                    v
Control Plane        Data Plane
                         |
                         v
                    Worker Nodes
                         |
                    +----+----+
                    |    |    |
                   Pod  Pod  Pod
```

---

# 8. Control Plane

The control plane manages the Kubernetes cluster.

It handles tasks such as:

* Kubernetes API
* Scheduling
* Cluster state
* Resource management

In EKS, AWS manages the Kubernetes control plane.

---

# 9. Data Plane

The data plane is where application workloads run.

It contains worker nodes.

```text
Data Plane
    |
    +-- Worker Node
    |      |
    |      +-- Pod
    |      +-- Pod
    |
    +-- Worker Node
           |
           +-- Pod
           +-- Pod
```

---

# 10. Worker Node

A worker node is a machine that runs Kubernetes Pods.

It provides:

* CPU
* Memory
* Networking
* Container runtime

The Kubernetes scheduler places Pods on worker nodes.

---

# 11. EKS IAM Architecture

IAM stands for **Identity and Access Management**.

Simplified architecture:

```text
IAM Role
   |
   +-- IAM Policies
          |
          v
     EKS Cluster
```

For worker nodes:

```text
IAM Role
   |
   +-- IAM Policies
          |
          v
     Worker Nodes
```

### Why IAM?

IAM controls what AWS resources a user, service, or EC2 worker node can access.

---

# 12. Terraform Modules

Terraform modules allow infrastructure to be divided into reusable components.

Example:

```text
eks/
|
+-- VPC Module
|
+-- EKS Module
|
+-- IAM
|
+-- Node Group
```

### Why use modules?

Modules make infrastructure:

* Easier to organize
* Reusable
* Easier to maintain
* Easier to understand

---

# 13. Terraform Commands

## Terraform Init

```bash
terraform init
```

### What?

Initializes the Terraform working directory.

### Why?

It downloads providers and prepares Terraform to work with the configuration.

---

## Terraform Init Reconfigure

```bash
terraform init -reconfigure
```

### Why?

Used when Terraform backend configuration needs to be reconfigured instead of using the existing backend settings.

---

## Terraform Plan

```bash
terraform plan
```

### What?

Shows what Terraform intends to create, modify, or destroy.

### Why?

It allows us to review changes before applying them.

```text
Terraform Configuration
        |
        v
terraform plan
        |
        v
Review Changes
        |
        v
terraform apply
```

---

## Terraform Apply

```bash
terraform apply
```

### What?

Creates or modifies AWS resources according to the Terraform configuration.

---

## Terraform Destroy

```bash
terraform destroy
```

### What?

Deletes resources managed by Terraform.

### Why?

Useful for removing development or test infrastructure.

Be careful because this can delete AWS resources.

---

# Day 4 Overall Architecture

```text
                         AWS
                          |
                         VPC
                          |
             +------------+------------+
             |                         |
             v                         v
       Public Subnets            Private Subnets
             |                         |
             v                         v
      Internet Gateway             NAT Gateway
                                       |
                                       v
                                    Internet

                          EKS Cluster
                              |
                 +------------+------------+
                 |                         |
                 v                         v
            Control Plane              Data Plane
                                      Worker Nodes
                                           |
                                  +--------+--------+
                                  |        |        |
                                 Pod      Pod      Pod
```

---

# Day 1 to Day 4 Learning Flow

```text
DAY 1
AWS EC2
   |
   v
SSH
   |
   v
Docker
   |
   v
Docker Compose
   |
   v
Go Containerization
   |
   v
Docker Image


DAY 2
Java
 |
 v
Gradle
 |
 v
Ad Service
 |
 v
Application Build


DAY 3
Java Containerization
        |
        v
Python Containerization
        |
        v
Rust Containerization
        |
        v
Docker Hub
        |
        v
Terraform Backend
        |
        +-- S3
        |
        +-- State Locking


DAY 4
AWS Networking
      |
      v
VPC
      |
      +-- Public Subnet
      +-- Private Subnet
      +-- Internet Gateway
      +-- NAT Gateway
      +-- Route Tables
      |
      v
EKS
      |
      +-- Control Plane
      +-- Data Plane
      +-- Worker Nodes
      +-- IAM
      |
      v
Terraform
```

# Key Concepts Learned

| Technology       | Purpose                                        |
| ---------------- | ---------------------------------------------- |
| AWS EC2          | Virtual server                                 |
| SSH              | Secure remote server access                    |
| Docker           | Containerization                               |
| Docker Compose   | Run multiple containers                        |
| Dockerfile       | Instructions to build an image                 |
| Docker Image     | Packaged application                           |
| Docker Container | Running image                                  |
| Docker Hub       | Container image registry                       |
| Go               | Product Catalog service                        |
| Java             | Ad service                                     |
| Python           | Recommendation service                         |
| Rust             | Shipping service                               |
| Terraform        | Infrastructure as Code                         |
| Terraform State  | Tracks managed infrastructure                  |
| S3               | Remote Terraform state storage                 |
| State Locking    | Prevents conflicting state operations          |
| VPC              | AWS virtual network                            |
| Subnet           | Network segment inside VPC                     |
| Internet Gateway | VPC internet connectivity                      |
| NAT Gateway      | Outbound internet access for private resources |
| Route Table      | Controls network routing                       |
| EKS              | Managed Kubernetes                             |
| Control Plane    | Manages Kubernetes cluster                     |
| Data Plane       | Runs workloads                                 |
| Worker Node      | Runs Kubernetes Pods                           |
| IAM              | AWS access control                             |
| Terraform Module | Reusable infrastructure configuration          |
