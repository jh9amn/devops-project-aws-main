# DevOps Project Notes

A step-by-step record of the commands, configuration files, and concepts used while deploying the microservices project on AWS EKS.

## Contents

1. [Day 1 – VM Setup, Tools, Docker Compose, and Product Catalog](#day-1--vm-setup-tools-docker-compose-and-product-catalog)
2. [Day 2 – Java Ad Service](#day-2--java-ad-service)
3. [Day 3 – Java and Python Docker Images](#day-3--java-and-python-docker-images)
4. [Docker Hub and Terraform State Backend](#docker-hub-and-terraform-state-backend)
5. [Day 4 – VPC and EKS Infrastructure](#day-4--vpc-and-eks-infrastructure)
6. [Day 5 – Connect to EKS and Deploy the Application](#day-5--connect-to-eks-and-deploy-the-application)
7. [Day 6 – Expose the Application with a LoadBalancer](#day-6--expose-the-application-with-a-loadbalancer)
8. [Day 7 – Ingress and AWS Load Balancer Controller](#day-7--ingress-and-aws-load-balancer-controller)
9. [Day 8 – Create and Test an Ingress Resource](#day-8--create-and-test-an-ingress-resource)

---

# Day 1 – VM Setup, Tools, Docker Compose, and Product Catalog

## 1. Connect to the EC2 instance

Open Git Bash or a terminal and move to the folder containing the EC2 key file.

```bash
cd /c/Users/amank/Downloads/
ssh -i devops-demo.pem ubuntu@15.252.146.101
```

Update the Ubuntu package list:

```bash
sudo apt update
```

## 2. Install Docker

Docker installation guide:

https://docs.docker.com/engine/install/ubuntu/

After installing Docker, add the `ubuntu` user to the Docker group. This allows Docker commands to run without writing `sudo` every time.

```bash
sudo usermod -aG docker ubuntu
newgrp docker
```

Log out and log in again if required.

Verify the installation:

```bash
docker ps
docker images
```

## 3. Install kubectl

Installation guide:

https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/

Download the latest stable kubectl binary:

```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
```

Check that the file was downloaded:

```bash
ls
```

Download and verify the checksum:

```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl.sha256"

echo "$(cat kubectl.sha256)  kubectl" | sha256sum --check
```

Install kubectl and verify it:

```bash
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
kubectl version --client
```

## 4. Install Terraform

Installation guide:

https://developer.hashicorp.com/terraform/install#linux

Add the HashiCorp GPG key and repository:

```bash
wget -O - https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg

echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(grep -oP '(?<=UBUNTU_CODENAME=).*' /etc/os-release || lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
```

Install and verify Terraform:

```bash
sudo apt update
sudo apt install terraform

terraform help
terraform --version
```

## 5. Run the project locally using Docker Compose

Check Docker Compose help:

```bash
docker compose -h
```

Clone the project repository and enter the project directory:

```bash
git clone https://github.com/iam-veeramalla/ultimate-devops-project-demo.git
cd ultimate-devops-project-demo/
ls -ltr
```

Start the project:

```bash
docker compose up
```

### Troubleshooting: No space left on device

Check the available disk space:

```bash
df -h
```

The EC2 instance volume was increased from 8 GB to 30 GB. Increasing the volume in AWS does not automatically expand the partition and filesystem inside Ubuntu.

Check the disk and partition information:

```bash
df -h
lsblk
```

Install the utility used to grow the partition:

```bash
sudo apt install cloud-guest-utils
```

Expand partition 1 on the NVMe disk:

```bash
sudo growpart /dev/nvme0n1 1
lsblk
df -h
```

Expand the filesystem:

```bash
sudo resize2fs /dev/nvme0n1p1
df -h
```

Start Docker Compose in detached mode:

```bash
docker compose up -d
```

### Security group note

If the application cannot be accessed using the EC2 public IP and port, check the EC2 security group inbound rules.

Application URL recorded in the notes:

http://65.0.75.123:8080/

---

## 6. Microservice containerization overview

The basic steps for containerizing a microservice are:

1. Create a `Dockerfile`.
2. Build a Docker image from the Dockerfile.
3. Run a container using the image.

Services recorded in the project:

| Microservice | Programming language |
|---|---|
| Product Catalog | Go |
| Ad Service | Java |
| Recommendation Service | Python |

# Product Catalog – Go

## 7. Prepare the Product Catalog application

Project directory: `src/product-catalog`

Project README:

https://github.com/jh9amn/ultimate-devops-project-demo/blob/main/src/product-catalog/README.md

Set a unique port for the Product Catalog service:

```bash
export PRODUCT_CATALOG_PORT=<any-unique-port>
```

Install Go:

```bash
sudo apt install golang-go
```

Build and run the application locally:

```bash
go build -o product-catalog .
ls -ltr
./product-catalog
```

## 8. Create a Dockerfile for Product Catalog

The project already contains a Dockerfile. The notes record removing it and creating a new one.

```bash
rm -rf Dockerfile
ls
git status
rm -rf product-catalog
vim Dockerfile
```

Dockerfile:

```dockerfile
# ============================================================
# STAGE 1: BUILD THE GO APPLICATION
# ============================================================

# Use the official Go image with Go version 1.22 and Alpine Linux.
# Go is required to compile and build the application.
# Alpine is a lightweight Linux distribution.
# AS builder gives this stage the name "builder".
FROM golang:1.22-alpine AS builder

# Set the working directory inside the container.
# All following commands will execute relative to this directory.
WORKDIR /usr/src/app

# Copy all project files from the host machine into the container.
# The first "." represents the current project directory on the host.
# The second "." represents the working directory inside the container.
# This includes Go source files and dependency configuration files.
COPY . .

# Download all Go modules required by the application.
# Go reads the go.mod file to identify project dependencies.
# Downloaded dependencies are used during the application build.
RUN go mod download

# Compile the Go application.
# go build compiles the Go source code.
# -o product-catalog specifies the name of the generated executable.
# ./ tells Go to build the package in the current directory.
RUN go build -o product-catalog ./


# ============================================================
# STAGE 2: CREATE THE FINAL RUNTIME IMAGE
# ============================================================

# Start a new stage using the lightweight Alpine Linux image.
# The Go compiler and build tools are not needed to run the application.
# This helps reduce the size of the final Docker image.
FROM alpine AS release

# Set the working directory inside the final runtime container.
WORKDIR /usr/src/app

# Copy the products directory from the host project into the container.
# This directory contains product data or other files required by the application.
# The application can access these files at runtime.
COPY ./products ./products

# Copy the compiled Go executable from the builder stage.
# --from=builder specifies that the file comes from the first build stage.
# /usr/src/app/product-catalog is the executable created during the build.
# ./ places the executable in the current working directory.
# This copies only the compiled application, not the complete Go build environment.
COPY --from=builder /usr/src/app/product-catalog ./

# Set the default port for the Product Catalog service.
# The application can read this environment variable to determine
# which port it should listen on.
# This value can be overridden when starting the container.
ENV PRODUCT_CATALOG_PORT=8088

# Define the command that starts the Product Catalog application.
# ./product-catalog runs the compiled Go executable.
# ENTRYPOINT makes this the main process when the container starts.
# The JSON/exec form runs the executable directly without a shell.
ENTRYPOINT ["./product-catalog"]
```

Build and run the Docker image:

```bash
docker build -t jh9amn/product-catalog:v1 .
docker run jh9amn/product-catalog:v1

docker images | grep jh9amn

docker build -t jh9amn/product-catalog:v2 .
docker run jh9amn/product-catalog:v2
```

---

# Day 2 – Java Ad Service

## 1. Move to the Ad Service directory

Project directory: `src/ad`

Check the Java version:

```bash
java --version
```

Update packages and install Java 21:

```bash
sudo apt update
sudo apt install -y openjdk-21-jdk-headless
```

## 2. Build and run the Java application

Make the Gradle wrapper executable:

```bash
chmod +x ./gradlew
```

Run the Gradle commands:

```bash
./gradlew
./gradlew installDist
```

Inspect the generated installation files:

```bash
ls -ltr
ls -ltr ./build/install/opentelemetry-demo-ad/bin/Ad
ls -ltr ./build/install/opentelemetry-demo-ad/bin
```

Set the Ad Service port and Feature Flag Service address:

```bash
export AD_PORT=9099
export FEATURE_FLAG_GRPC_SERVICE_ADDR=featureflagservice:50053
```

Run the application:

```bash
./build/install/opentelemetry-demo-ad/bin/Ad
```

---

# Day 3 – Java and Python Docker Images

## 1. Containerize the Java Ad Service

Move to the Ad Service directory and create a Dockerfile:

```bash
vim Dockerfile
```

Dockerfile:

```dockerfile
# ============================================================
# STAGE 1: BUILD THE APPLICATION
# ============================================================

# Use Eclipse Temurin with JDK 21.
# JDK provides the tools required to compile and build Java applications.
# Name this stage "builder" so we can copy its output into the final stage.
FROM eclipse-temurin:21-jdk AS builder

# Set the working directory inside the container.
# All following commands will execute relative to this directory.
WORKDIR /usr/src/app/

# Copy the Gradle wrapper and build configuration files.
# gradlew*       -> Gradle wrapper scripts.
# settings.gradle* -> Defines the Gradle project and its modules.
# build.gradle  -> Contains build tasks, plugins, and dependencies.
# The final "." represents the current working directory in the container.
COPY gradlew* settings.gradle* build.gradle .

# Copy the Gradle directory.
# It contains the Gradle wrapper configuration and supporting files
# needed to run the project's configured Gradle version.
COPY ./gradle ./gradle

# Give execute permission to the Gradle wrapper.
# This allows us to run it using ./gradlew.
RUN chmod +x ./gradlew

# Run Gradle to initialize the project and perform its default task.
# The Gradle wrapper downloads the configured Gradle distribution if needed.
RUN ./gradlew

# Run the custom downloadRepos Gradle task.
# This project uses this task to download or prepare required dependencies.
RUN ./gradlew downloadRepos

# Copy the complete project source code into the container.
# The first "." represents the project directory on the host machine.
# The second "." represents the current working directory in the container.
COPY . .

# Copy the "pb" directory from the host into the container as "proto".
# These files are required by the application build process.
COPY ./pb ./proto

# Ensure the Gradle wrapper has executable permission.
# This makes sure it can be executed after copying the project files.
RUN chmod +x ./gradlew

# Build the application distribution using Gradle's installDist task.
# installDist compiles the application and creates a distribution
# containing the executable scripts and required application files.
# -PprotoSourceDir=./proto passes a project property to Gradle.
# This property tells the build where to find the protocol source files.
# The generated distribution is placed inside the build/install directory.
RUN ./gradlew installDist -PprotoSourceDir=./proto


# ============================================================
# STAGE 2: CREATE THE FINAL RUNTIME IMAGE
# ============================================================

# Start a new stage using Eclipse Temurin with Java Runtime Environment 21.
# JRE provides everything needed to run the Java application.
# We use JRE instead of JDK because compilation is already completed.
# This helps keep the final Docker image smaller.
FROM eclipse-temurin:21-jre

# Set the working directory for the final runtime container.
WORKDIR /usr/src/app/

# Copy the generated application files from the builder stage.
# --from=builder specifies that the files come from the first build stage.
# /usr/src/app/ is the source directory inside the builder stage.
# ./ is the destination directory in the final runtime image.
# This copies the built application without copying the JDK build environment.
COPY --from=builder /usr/src/app/ ./

# Set the default port for the Ad Service.
# The application can read this environment variable to determine
# which port it should use.
# This value can be overridden when starting the container.
ENV AD_PORT=9099

# Define the command that starts the Ad Service when the container runs.
# This is the executable script generated by Gradle's installDist task.
# It starts the compiled Java application.
# The JSON/exec form runs the executable directly without a shell.
ENTRYPOINT ["./build/install/opentelemetry-demo-ad/bin/Ad"]
```

Build and run the image:

```bash
docker build -t jh9amn/adservice:v1 .
docker run jh9amn/adservice:v1
```

## 2. Containerize the Python Recommendation Service

Move to the Recommendation Service directory:

```bash
cd /ultimate-devops-project-demo/src/recommendation
```

Remove the existing Dockerfile and create a new one:

```bash
rm -rf Dockerfile
vim Dockerfile
```

Dockerfile:

```dockerfile
# ============================================================
# STAGE 1: SET UP THE PYTHON APPLICATION
# ============================================================

# Use the official Python image with Python version 3.12.
# slim-bookworm is a lightweight version based on Debian Bookworm.
# AS base gives this stage the name "base".
FROM python:3.12-slim-bookworm AS base

# Set the working directory inside the container.
# All following commands will execute relative to this directory.
# Docker creates the directory if it does not already exist.
WORKDIR /usr/src/app

# Copy the requirements.txt file from the host project
# into the working directory inside the container.
# requirements.txt contains the Python packages and their versions
# required by the application.
COPY requirements.txt ./

# Upgrade pip to the latest available version.
# pip is Python's package installer.
# --upgrade ensures that the existing pip version is updated.
RUN pip install --upgrade pip

# Install all Python dependencies listed in requirements.txt.
# -r tells pip to read the package names and versions from the file.
# These packages are required for the application to run.
RUN pip install -r requirements.txt

# Copy the remaining project files from the host machine
# into the container's working directory.
# This includes the Python source code and other application files.
# The first "." represents the project directory on the host.
# The second "." represents the current working directory in the container.
COPY . .


# ============================================================
# STAGE 2: START THE PYTHON APPLICATION
# ============================================================

# Define the default command that runs when the container starts.
# ENTRYPOINT specifies the main process of the container.
# "python" invokes the Python interpreter installed in the base image.
# "recommendation_server.py" is the Python file that starts the
# Recommendation Server application.
# The JSON/exec form runs the command directly without a shell.
ENTRYPOINT ["python", "recommendation_server.py"]
```

Build and run the image:

```bash
docker build -t jh9amn/recommendationservice:v1 .
docker run jh9amn/recommendationservice:v1
```

## 3. Generate a Dockerfile locally

Docker can help generate starter files for a project:

```bash
docker init
```

On Git Bash for Windows, the notes also record:

```bash
winpty docker init
```

Select the required options and build the image:

```bash
docker build .
```

## 4. Rust shipping service

The notes also record local containerization of the Rust Shipping service.

---

# Docker Hub and Terraform State Backend

## 1. Push Docker images to Docker Hub

Log in to Docker Hub from the EC2 instance:

```bash
docker login docker.io
```

List the project images:

```bash
docker images | grep jh9amn
```

Push the images:

```bash
docker push jh9amn/product-catalog:v2
```

Alternatively, use the complete Docker Hub image name:

```bash
docker push docker.io/jh9amn/product-catalog:v2
docker push docker.io/jh9amn/adservice:v1
docker push docker.io/jh9amn/recommendationservice:v1
```

Run locally with docker-compose.yml file and Access whole service with frontend microservice
```bash
docker compose down
docker compose up
## without logs
docker compose up -d
```


## 2. AWS CLI Configuration

### Configure AWS CLI to perform Terraform operations

Before using Terraform to create or manage AWS resources, configure AWS CLI on your local machine.

### Step 1: Install and verify AWS CLI

```bash
# Check the installed AWS CLI version.
aws --version
````

### **Step 2: Create AWS security credentials**

- Log in to your AWS account.
- Open IAM (Identity and Access Management).
- Create an IAM user with the required permissions.
- Generate an Access Key ID and Secret Access Key.
- Keep these credentials secure.

### **Step 3: Configure AWS credentials**

```
# Start the AWS CLI configuration process.
aws configure
```

Enter the following details when prompted:

```
AWS Access Key ID:     <your-access-key-id>
AWS Secret Access Key: <your-secret-access-key>
Default region name:   ap-south-1
Default output format: json
```

**Configuration details:**

- **Access Key ID:** Identifies the IAM user's access key.
- **Secret Access Key:** Secret credential associated with the access key.
- **Default Region:** AWS region where you want to create resources. For example, `ap-south-1` (Mumbai).
- **Output Format:** Defines how AWS CLI displays command output, such as `json`, `text`, or `table`.

### **Step 4: Verify AWS configuration files**

```
# List files inside the AWS configuration directory.
ls ~/.aws/
```

Expected directory structure:

```
.aws/
├── credentials
└── config
```

- `credentials`: Stores AWS Access Key ID and Secret Access Key.
- `config`: Stores default region and output format settings.

### **Step 5: Verify AWS authentication**

```
# Display the identity associated with the configured AWS credentials.
aws sts get-caller-identity
```

If configuration is successful, AWS returns details such as:

- AWS Account ID
- IAM User or Role ARN
- User ID

### **Important Security Notes**

- Never upload AWS credentials to GitHub.
- Never share your Secret Access Key.
- Do not hardcode AWS credentials in Terraform configuration files.
- Use IAM roles or AWS IAM Identity Center where appropriate.
- Follow the principle of least privilege by granting only the permissions required.

### **Step 6: Configure Terraform AWS Provider**

Once AWS CLI is configured, Terraform can use the credentials to authenticate with your AWS account.

Example `provider.tf`:

```
provider "aws" {
  region = "ap-south-1"
}
```

**Why is AWS CLI configuration required for Terraform?**

Terraform uses AWS credentials to authenticate with your AWS account. Once configured, the AWS provider can communicate with AWS services to create, update, and delete infrastructure resources.

```
```
## 3. Terraform remote state backend resources

The backend configuration uses:

- An S3 bucket to store the Terraform state file.
- A DynamoDB table for state locking.

File: `backend/main.tf`

```hcl
# Configure the AWS Provider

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

Initialize Terraform and create the resources:

```bash
terraform init
terraform plan
terraform apply
```

---

# Day 4 – VPC and EKS Infrastructure

## 1. VPC module

The VPC notes cover these networking components:

- VPC
- Public subnet
- Private subnet
- Internet Gateway (IGW)
- NAT Gateway
- Route tables

The original notes associate the public and private subnet routing with the Internet Gateway and NAT Gateway.

## 2. EKS module and cluster components

The infrastructure is divided into the control plane and data plane.

| Component | Purpose recorded in the notes |
|---|---|
| Master node / control plane | EKS cluster management |
| Worker node / data plane | Runs application workloads |
| Cluster IAM role | IAM role and policy for the EKS cluster |
| Node IAM role | IAM role and policy for worker nodes |
| Node group | Group of worker nodes |

## 3. Terraform project commands

Project directory: `/e/eks`

Repository:

https://github.com/jh9amn/eks

Run Terraform commands:

```bash
cd /e/eks
ls -ltr

terraform init
terraform init -reconfigure
terraform plan
terraform apply
terraform destroy
```

---

# Day 5 – Kubernetes Deployment

## 1. Install and configure kubectl

Install kubectl on the VM:

https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/

Check the client and cluster versions:

```bash
kubectl version --client
kubectl version
```

The client version is the version of kubectl. The server version is the Kubernetes cluster version.

View and switch Kubernetes contexts:

```bash
kubectl config view
kubectl config current-context
kubectl config use-context cluster-name
```

## 2. Install AWS CLI

Install unzip:

```bash
sudo apt install unzip -y
```

AWS CLI installation guide:

https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html

Download and install AWS CLI version 2:

```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"

unzip awscliv2.zip
sudo ./aws/install
```

Configure AWS credentials:

```bash
vim ~/.aws/credentials
aws configure
```

Connect kubectl to the EKS cluster:

```bash
aws eks update-kubeconfig --region us-west-2 --name my-eks-cluster
```

Check the active context and worker nodes:

```bash
kubectl config view
kubectl config current-context
kubectl get nodes
```

If the nodes are listed, kubectl is communicating with the EKS cluster.

For more reference, check each service folder have two kubernetes files deploy.yaml and svc.yaml:

https://github.com/jh9amn/ultimate-devops-project-demo/tree/main/kubernetes

## 3. Kubernetes Service Accounts

The notes distinguish between a user account and a ServiceAccount used by workloads such as Pods.

A Pod running a microservice may need a ServiceAccount. The ServiceAccount can be associated with permissions through role-based access control and, in EKS, IAM integration.

Useful commands:

```bash
kubectl get sa
kubectl config get-contexts
kubectl get sa -h
```

## 4. Kubernetes Deployments: scaling and healing

Containers are ephemeral. A container or Pod can stop, restart, or be replaced.

Kubernetes Deployments help manage application replicas. The notes identify these key capabilities:

- Scaling: increase or decrease the number of running replicas.
- Healing: replace failed Pods to maintain the desired number of replicas.
- High availability: run multiple replicas.
- Load balancing: distribute traffic through a Kubernetes Service.
- Service discovery: allow services to communicate without depending on changing Pod IP addresses.

Kubernetes deployement resource taking care of Scaling and Healing.

## 5. Kubernetes Services and service discovery

Example communication:

```text
Frontend -> Service -> Backend
```

A backend Pod may receive a different IP address after it is restarted or replaced. A Kubernetes Service provides a stable way to reach the backend.

Services use labels and selectors to identify the Pods that should receive traffic.

The notes also record this traffic flow:

```text
User -> Service -> Frontend
```

## 6. Deployment YAML structure

The following is the Deployment structure recorded in the notes. The original notes contain placeholders that must be filled with the actual project values.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name:
  labels:

spec:
  replicas:
  template:
    metadata:
      labels:
        app.kubernetes.io/name: ad
        app.kubernetes.io/: teamname
    spec:
      serviceAccount:
      containers:
        - name: adservice
          image:
          ports:
          env:
          volume:
```

## 7. Service YAML structure

The notes record the following Service structure:

```yaml
apiVersion: v1
kind: Service
metadata:
  name:
  labels:

spec:
  type: ClusterIP # ClusterIP / NodePort / LoadBalancer
  ports:
    - port: 8080
      targetPort: 8080
  selector:
```

## 8. Deploy the application on EKS

Connect to the EC2 instance and check the current Kubernetes context:

```bash
kubectl config current-context
kubectl get all
kubectl get all -n demo
```

Move to the project Kubernetes directory:

```bash
cd ultimate-devops-project-demo/
cd Kubernetes/
ls -ltra
```

Apply the ServiceAccount and application manifests:

```bash
kubectl apply -f serviceaccount.yaml
kubectl get sa

kubectl apply -f ad/
```

The notes also record creating and applying a combined YAML file:

```bash
kubectl apply -f complete-deploy.yaml
```

Check the deployed resources:

```bash
kubectl get pods
kubectl get svc
kubectl get all
```

## 9. How microservices communicate

The notes use the Shipping and Quote services as an example.

The Shipping Pod uses the Quote Service name to communicate with it. Kubernetes Service Discovery resolves the Service name and routes traffic to the matching Pods.

The notes record that service addresses are supplied through environment variables and ConfigMaps. This project uses environment variables.

## 10. Kubernetes Service types

| Service type | Access |
|---|---|
| ClusterIP | Accessible only from within the Kubernetes cluster |
| NodePort | Exposes the Service through a port on a cluster node; access is generally within the VPC unless networking allows otherwise |
| LoadBalancer | Creates an external load balancer for access from outside the cluster |

Recorded LoadBalancer flow:

```text
API Server -> CCM -> AWS -> Load Balancer -> Service
```

Check the Frontend Proxy Service:

```bash
kubectl get svc | grep frontendproxy
```

---

# Day 6 – Expose the Application with a LoadBalancer

## 1. Connect to EC2

```bash
cd /c/Users/amank/Downloads/
ssh -i devops-demo.pem ubuntu@15.252.146.101
```

Move to the Kubernetes directory:

```bash
cd /ultimate-devops-project-demo/kubernetes
```

Find the Frontend Proxy Service:

```bash
kubectl get svc | grep frontendproxy
```

## 2. Change the Service type to LoadBalancer

Edit the Frontend Proxy Service:

```bash
kubectl edit svc opentelemetry-demo-frontendproxy
```

Change the Service type:

```yaml
spec:
  type: LoadBalancer
```

The notes mention that provisioning the AWS Load Balancer may take at least five minutes.

Check the Service:

```bash
kubectl get svc opentelemetry-demo-frontendproxy
```

When the external address is assigned, use the LoadBalancer DNS name to access the application.

Example format recorded in the notes:

```text
a77f1__________.elb.amazonaws.com/8080

http://ac1daccb073f54408a6edbab4a911377-1458146664.us-west-2.elb.amazonaws.com:8080/product/66VCHSJNUP
```

## 3. LoadBalancer notes

The notes include a section to study the disadvantages of the LoadBalancer Service type and the advantages of using Ingress.

In Kubernetes, both **LoadBalancer** and **Ingress** expose applications outside the cluster. However, Ingress provides a more flexible and cost-effective way to manage external HTTP/HTTPS traffic.

Let's understand the disadvantages of LoadBalancer and the advantages of Ingress.

## **1. Disadvantages of LoadBalancer Service Type**

When you create a Kubernetes Service with `type: LoadBalancer`, Kubernetes provisions an external load balancer through your cloud provider (AWS, Azure, GCP, etc.).

[Exposing Kubernetes Services - Load Balancers - Kemp](https://images.openai.com/static-rsc-4/pYGB-_sWAmeytIMSYhpg7wpAMgGhv0u4OIvvv7DS1SxIOaQFdbfRe7GPoL_u5shNuxa2xcm3kIB8skr7OoaZXrW9zDMsjdrUDZq8nloX3fJOQh8ERtJX_P53RbUtNm0BkGANI_8i-9rm2f4XZEA8_PhmkQmYkYH7bMbikQ4jXrU?purpose=inline)

[kemptechnologies.com](https://kemptechnologies.com/blog/exposing-kubernetes-services-load-balancer?utm_source=chatgpt.com)

**Disadvantages:**

1\. **High Cost:** Every LoadBalancer Service can provision a separate cloud load balancer. If you have 10 applications, you might need 10 load balancers, increasing infrastructure costs.

2\. **Resource Consumption:** Multiple load balancers consume additional cloud resources.

3\. **Limited Routing:** LoadBalancer primarily exposes services at the network level (TCP/UDP). It does not natively provide advanced HTTP routing based on URL paths or hostnames.

4\. **Difficult Management:** Managing multiple external IP addresses and load balancers becomes complex as the number of applications grows.

5\. **Limited Flexibility:** Advanced routing features, such as path-based routing, hostname-based routing, and SSL termination, generally require additional configurations or components.

## **2. Advantages of Ingress**

Ingress is a Kubernetes API object that manages external HTTP and HTTPS traffic to multiple services inside a Kubernetes cluster.

It works with an **Ingress Controller**, such as NGINX Ingress Controller or AWS Load Balancer Controller.

[Kubernetes Ingress Controller Simplified: Route Traffic Efficiently | Gideon Adurota posted on the topic | LinkedIn](https://images.openai.com/static-rsc-4/dr6EXUU1jmsdGSIpb2VpE42wcKzGpR7WrYClgJYNE90XY2ksWgSL4SMGIj34G6CrbOW28L0l2AhpFa2pucTrKPuGzT1Aa_X1sspwQoDtXjmWMWqWtz4Tub2YFTIkAvMx_Ht4OgxYuvFVNdbIYk6p1WZ4x0yAtr2pNej50oKSvDI?purpose=inline)

[linkedin.com](https://www.linkedin.com/posts/gideonadurota_devops-ingress-traffic-activity-7421526002264272896-GJ7R?utm_source=chatgpt.com)

**Advantages:**

1\. **Cost Effective:** A single Ingress Controller can route traffic to multiple services, reducing the need for separate external load balancers.

2\. **Path-Based Routing:** Routes traffic to different services based on URL paths.

- `/api` → Backend Service
- `/admin` → Admin Service
- `/products` → Product Service

3\. **Host-Based Routing:** Routes traffic based on domain names.

- `api.example.com` → API Service
- `shop.example.com` → Shop Service

4\. **SSL/TLS Termination:** Supports HTTPS and can manage TLS certificates at the Ingress Controller level.

5\. **Centralized Traffic Management:** You can manage routing rules for multiple applications from a centralized configuration.

6\. **Scalability:** Makes it easier to expose and manage multiple microservices using a common entry point.

## **3. LoadBalancer vs Ingress**

| Feature             | LoadBalancer            | Ingress                                       |
| ------------------- | ----------------------- | --------------------------------------------- |
| External access     | Yes                     | Yes                                           |
| Cloud load balancer | Usually one per Service | Depends on controller architecture            |
| Cost                | Can be expensive        | Often more cost-effective                     |
| Path-based routing  | Not natively            | Yes                                           |
| Host-based routing  | Not natively            | Yes                                           |
| SSL/TLS termination | Depends on provider     | Supported                                     |
| HTTP/HTTPS routing  | Basic                   | Advanced                                      |
| Multiple services   | Separate LB per Service | One controller can route to multiple Services |

## **4. Practical Example**

Suppose you are deploying an e-commerce application with three microservices:

- Frontend
- Backend
- Admin Dashboard

**Approach 1: Using LoadBalancer**

[How to Create a Kubernetes Cluster Locally - Simple Tutorial | Capital One](https://images.openai.com/static-rsc-4/-WrNIAsNGCCUjvn8dT8z__GsBanR0a2nlDBsVNbiv2CqOsLxXqA5PJHhjz2jBsdiwh0WezP01qWh3GNyW_LqKSu4SRHsMyYvJfzAsijNTRZJjMbXf3y-5EGdW7omOF6-0oAkzjRJaSTFzZ0m6_mIu1lCIRKrPRIcZkfK5_8zi4w?purpose=inline)

[capitalone.com](https://www.capitalone.com/tech/software-engineering/create-and-deploy-kubernetes-clusters/?utm_source=chatgpt.com)

You may need three external load balancers:

- LoadBalancer 1 → Frontend
- LoadBalancer 2 → Backend
- LoadBalancer 3 → Admin Dashboard

This can increase cloud infrastructure costs.

**Approach 2: Using Ingress**

[Exposing Kubernetes services to the internet | Scaleway Documentation](https://images.openai.com/static-rsc-4/uhwEq13_pT5uz2RoOyLYPs7EsAY5FRZ2jxJimDIW_svr5jdeZjptTOWyBkETVttV5dDvdAwWsJgGRUJeoEDtnexKPCsevQIBnl7soSWvadcFrNE33V1pjhoKaqh2JQU7BUwMgH0wbFqxo10vmrG1WpU6l71XaBLVJjEC6bDFxJk?purpose=inline)

[scaleway.com](https://www.scaleway.com/en/docs/kubernetes/reference-content/exposing-services/?utm_source=chatgpt.com)

You can use one Ingress Controller to route traffic:

| URL                 | Destination     |
| ------------------- | --------------- |
| `example.com/`      | Frontend        |
| `example.com/api`   | Backend         |
| `example.com/admin` | Admin Dashboard |

One external entry point can handle requests for all three services.

## **5. Important: How Ingress Works**

The architecture looks like this:

**Internet / Client**

**Cloud LoadBalancer**

External entry point

**Ingress Controller (NGINX)**

Evaluates routing rules

**Frontend**

Service

**Backend**

Service

**Admin**

Service

**Important distinction:**

- Ingress is a set of routing rules.
- Ingress Controller actually implements those rules and handles traffic.
- A LoadBalancer Service can expose the Ingress Controller externally.

## **6. Interview Answer**

**Question: Why do we prefer Ingress over LoadBalancer in Kubernetes?**

"In Kubernetes, using the LoadBalancer Service type for every application can increase infrastructure costs because each Service may provision a separate cloud load balancer. Ingress solves this problem by providing a centralized entry point to manage traffic for multiple applications. It supports host-based routing, path-based routing, and SSL/TLS termination. Therefore, Ingress is generally more cost-effective and flexible when managing multiple HTTP/HTTPS-based microservices."

Remember for interviews

**LoadBalancer = External exposure for an individual Service.**

**Ingress = Centralized HTTP/HTTPS routing for multiple Services.**

*One more thing:* Ingress is primarily for HTTP/HTTPS traffic. For TCP/UDP workloads or direct external exposure, LoadBalancer can still be the better choice. Also, Kubernetes Ingress is now a frozen API; Gateway API is the recommended direction for more advanced traffic management.

---

# Day 7 – Ingress and AWS Load Balancer Controller

## 1. Why Ingress is used

The notes compare accessing an application through a LoadBalancer DNS name with accessing it through a domain name.

DNS lookup examples:

```bash
nslookup amazon.com
nslookup LB-service-our-dns
```

The recorded concern is that users may access the application through the LoadBalancer DNS name rather than the intended domain.

The traffic flow recorded in the notes is:

```text
User -> LoadBalancer -> Frontend
```

## 2. Ingress resource structure

Ingress defines rules for incoming HTTP/HTTPS traffic and routes that traffic to Kubernetes Services.

The notes record this basic structure:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name:
  labels:

spec:
  rules:
    - host: amazon.com
      http:
        paths:
          - path: /
            backend:
              service:
```

## 3. Kubernetes traffic flow

The notes summarize the responsibilities as follows:

- Deployment manages Pods, including scaling and healing.
- Service provides service discovery and stable access to Pods.
- Ingress customizes incoming traffic routing.

Recorded flow:

```text
Pods <- Deployment <- Service <- Ingress Resource
```

Ingress resource and Ingress Controller flow:

```text
Ingress -> Ingress Controller -> LoadBalancer
```

The notes mention these Ingress Controller options:

- AWS Load Balancer Controller (ALB)
- NGINX Ingress Controller

## 4. Prepare the AWS Load Balancer Controller

Connect to the EC2 instance and check the tools and cluster context:

```bash
eksctl version
kubectl config current-context
```

Reference guide:

https://github.com/jh9amn/ultimate-devops-project-aws/blob/main/14-kubernetes-ingress-controller.md

Topics recorded for this setup:

- OIDC Connector
- OIDC Provider
- IAM Role and Policy
- ELB
- ALB
- EKS
- ServiceAccount

## 5. How a Pod accesses AWS resources

Question recorded in the notes:

**How can a Pod inside an EKS cluster perform an operation on a resource outside the EKS cluster?**

Answer recorded in the notes:

Every Pod has a ServiceAccount. Create an IAM role with the required permissions, then connect the IAM role to the Kubernetes ServiceAccount using the IAM OIDC provider.

## 6. Associate the IAM OIDC provider with the EKS cluster

Set the cluster name and retrieve the OIDC ID:

```bash
export cluster_name=my-eks-cluster

oidc_id=$(aws eks describe-cluster \
  --name $cluster_name \
  --query "cluster.identity.oidc.issuer" \
  --output text | cut -d '/' -f 5)

echo $oidc_id
```

Associate the OIDC provider:

```bash
eksctl utils associate-iam-oidc-provider \
  --cluster $cluster_name \
  --approve
```

## 7. Download the AWS Load Balancer Controller IAM policy

Download the policy file:

```bash
curl -O https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/v2.11.0/docs/install/iam_policy.json
```

Check the downloaded file:

```bash
ls
cat iam_policy.json
```

## 8. Create the IAM policy

Run the following command to create the IAM policy in AWS:

```bash
aws iam create-policy \
  --policy-name AWSLoadBalancerControllerIAMPolicy \
  --policy-document file://iam_policy.json
```

## 9. Create the IAM ServiceAccount

Create a Kubernetes ServiceAccount and associate it with the IAM role and policy:

```bash
eksctl create iamserviceaccount \
  --cluster=<your-cluster-name> \
  --namespace=kube-system \
  --name=aws-load-balancer-controller \
  --role-name AmazonEKSLoadBalancerControllerRole \
  --attach-policy-arn=arn:aws:iam::<your-aws-account-id>:policy/AWSLoadBalancerControllerIAMPolicy \
  --approve
```

Replace the placeholders with the actual cluster name and AWS account ID.

## 10. Install the AWS Load Balancer Controller using Helm

Add the EKS Helm repository and update it:

```bash
helm repo add eks https://aws.github.io/eks-charts
helm repo update eks
```

Install the controller:

```bash
helm install aws-load-balancer-controller eks/aws-load-balancer-controller \
  -n kube-system \
  --set clusterName=<your-cluster-name> \
  --set serviceAccount.create=false \
  --set serviceAccount.name=aws-load-balancer-controller \
  --set region=<region> \
  --set vpcId=<your-vpc-id>
```

Check the controller Pods and logs:

```bash
kubectl get pods -n kube-system
kubectl logs aws-load-balancer-controller------ -n kube-system
```

The notes record that successful installation should be checked by confirming that the controller is running and that its logs do not show errors.

---

# Day 8 – Create and Test an Ingress Resource

## 1. Change the Frontend Proxy Service to NodePort

Connect to the EC2 instance and check the current Service configuration:

```bash
kubectl edit svc opentelemetry-demo-frontendproxy
```

Change the Service type from `LoadBalancer` to `NodePort`:

```yaml
spec:
  type: NodePort
```

## 2. Create the Ingress YAML file

Move to the project Kubernetes directory and then to the Frontend Proxy directory:

```bash
cd ultimate-devops-project-demo/Kubernetes/
cd frontendendproxy/
ls
```

Create the Ingress manifest:

```bash
vim ingress.yaml
```

Ingress configuration recorded in the notes:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: frontend-proxy
  annotations:
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip

spec:
  ingressClassName: alb
  rules:
    - host: example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: opentelemetry-demo-frontendproxy
                port:
                  number: 8080
```

## 3. Apply the Ingress resource

```bash
kubectl apply -f ingress.yaml
kubectl get ing
```

## 4. Troubleshoot when the Ingress address is not assigned

Check the controller Pods:

```bash
kubectl get pods -n kube-system
```

Check the controller logs:

```bash
kubectl logs aws-load-balancer-controller-86---- -n kube-system
```

Check the LoadBalancer DNS name:

```bash
nslookup k8s-default-frontend-68e--------
```

The notes also record adding a local DNS mapping through the `/etc/hosts` file:

```bash
sudo vim /etc/hosts
```

Add the IP address and domain mapping:

```text
ip-address example.com
```

---

# Project Repository Links

- ReadMe for Each step and concept: https://github.com/jh9amn/opentelemetry-project-aws-main-handson/edit/main/README.md
- Main project: https://github.com/jh9amn/ultimate-devops-project-demo
- EKS Terraform project: https://github.com/jh9amn/eks
- AWS Ingress Controller guide: https://github.com/jh9amn/ultimate-devops-project-aws/blob/main/14-kubernetes-ingress-controller.md
- Product Catalog README: https://github.com/jh9amn/ultimate-devops-project-demo/blob/main/src/product-catalog/README.md
- Docker installation: https://docs.docker.com/engine/install/ubuntu/
- kubectl installation: https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/
- Terraform installation: https://developer.hashicorp.com/terraform/install#linux
- AWS CLI installation: https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html
- Kubernetes Service and deployment: https://github.com/jh9amn/ultimate-devops-project-demo/tree/main/kubernetes


---

## Notes

- Commands and configuration examples are organized from the supplied notes.
- Values shown inside angle brackets, such as `<your-cluster-name>`, are placeholders and must be replaced before running the commands.
- Some original notes contained incomplete YAML fields, shortened resource names, or example DNS names. Those are retained as placeholders where the original value was not available.
