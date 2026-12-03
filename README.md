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
10. [Day 9 – Route 53, GitHub Actions CI, and GitOps with Argo CD](#day-9--route-53-github-actions-ci-and-gitops-with-argo-cd)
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

## 3. Kubernetes: LoadBalancer vs Ingress

The notes include a section to study the disadvantages of the LoadBalancer Service type and the advantages of using Ingress.

## 1. LoadBalancer Service Type

A LoadBalancer Service exposes a Kubernetes application externally using a cloud provider's load balancer (AWS, Azure, GCP).

### Disadvantages of LoadBalancer

1. **High Cost:** Every LoadBalancer Service may provision a separate cloud load balancer, increasing infrastructure costs.

2. **Resource Consumption:** Multiple load balancers consume additional cloud resources.

3. **Limited Routing:** Does not natively support advanced HTTP routing based on URL paths or hostnames.

4. **Difficult Management:** Managing multiple external IP addresses and load balancers becomes complex as applications grow.

5. **Limited Flexibility:** Advanced routing and traffic management may require additional configurations or components.

---

## 2. Ingress

Ingress is a Kubernetes API object that manages external HTTP and HTTPS traffic and routes it to multiple Services inside a Kubernetes cluster.

It requires an **Ingress Controller**, such as NGINX Ingress Controller or AWS Load Balancer Controller, to implement the routing rules.

### Advantages of Ingress

1. **Cost Effective:** A single Ingress Controller can route traffic to multiple Services, reducing the need for separate external load balancers.

2. **Path-Based Routing:** Routes traffic based on URL paths.
   - `/api` -> Backend Service
   - `/admin` -> Admin Service
   - `/products` -> Product Service

3. **Host-Based Routing:** Routes traffic based on domain names.
   - `api.example.com` -> API Service
   - `shop.example.com` -> Shop Service

4. **SSL/TLS Termination:** Supports HTTPS and TLS certificate management at the Ingress Controller level.

5. **Centralized Traffic Management:** Manages routing rules for multiple applications from a centralized configuration.

6. **Scalability:** Makes it easier to expose and manage multiple microservices through a common entry point.

---

## 3. LoadBalancer vs Ingress

| Feature | LoadBalancer | Ingress |
|---|---|---|
| External Access | Yes | Yes |
| Cloud Load Balancer | Usually one per Service | Depends on Controller |
| Cost | Can be expensive | Often more cost-effective |
| Path-Based Routing | Not natively | Yes |
| Host-Based Routing | Not natively | Yes |
| SSL/TLS Termination | Depends on provider | Supported |
| HTTP/HTTPS Routing | Basic | Advanced |
| Multiple Services | Separate LB per Service | One Controller can route to multiple Services |

---

## 4. Practical Example

Suppose you are deploying an e-commerce application with three microservices:

- Frontend
- Backend
- Admin Dashboard

### Approach 1: Using LoadBalancer

You may need three external load balancers:

- LoadBalancer 1 -> Frontend
- LoadBalancer 2 -> Backend
- LoadBalancer 3 -> Admin Dashboard

**Problem:** This can increase cloud infrastructure costs.

### Approach 2: Using Ingress

You can use one Ingress Controller to route traffic:

| URL | Destination |
|---|---|
| `example.com/` | Frontend |
| `example.com/api` | Backend |
| `example.com/admin` | Admin Dashboard |

**Benefit:** One external entry point can handle requests for all three Services.

---

## 5. How Ingress Works

The request flow is:

```text
Internet / Client
       |
       v
Cloud LoadBalancer
       |
       v
Ingress Controller (NGINX)
       |
       v
Ingress Routing Rules
       |
       +------> Frontend Service
       |
       +------> Backend Service
       |
       +------> Admin Service
```

### Important Concepts

- **Ingress:** A Kubernetes API object containing routing rules.
- **Ingress Controller:** Implements those rules and manages incoming traffic.
- **LoadBalancer Service:** Can expose the Ingress Controller externally.

---

## 6. Interview Answer

**Q: Why do we prefer Ingress over LoadBalancer in Kubernetes?**

In Kubernetes, using the LoadBalancer Service type for every application can increase infrastructure costs because each Service may provision a separate cloud load balancer.

Ingress solves this problem by providing a centralized entry point to manage traffic for multiple applications. It supports host-based routing, path-based routing, and SSL/TLS termination.

Therefore, Ingress is generally more cost-effective and flexible when managing multiple HTTP/HTTPS-based microservices.

---

## 7. Key Takeaways

- **LoadBalancer:** Exposes an individual Service externally.
- **Ingress:** Provides centralized HTTP/HTTPS routing for multiple Services.
- **Ingress Controller:** Implements Ingress routing rules.
- **Cost Optimization:** Ingress can reduce the need for multiple external load balancers.
- **Use LoadBalancer:** When direct external exposure or TCP/UDP access is required.

**Note:** Kubernetes Ingress API is frozen. For advanced traffic management and newer Kubernetes networking capabilities, consider the Gateway API.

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

Install eksctl:

```bash
curl --silent --location "https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" -o eksctl.tar.gz

tar -xzf eksctl.tar.gz -C /tmp && rm eksctl.tar.gz
sudo mv /tmp/eksctl /usr/local/bin

eksctl version
```

```bash
kubectl config current-context
```

Deploy to ALB Ingress Controller Steps and Reference guide:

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

## Day 9 – Route 53, GitHub Actions CI, and GitOps with Argo CD

This guide explains how to connect a custom domain to a Kubernetes application, automate build and image publishing with GitHub Actions, and deploy application changes using Argo CD.

The examples use the Product Catalog service and assume that:
- The application is stored in a GitHub repository.
- The application has a Dockerfile in `src/product-catalog/`.
- Kubernetes manifests are stored in `kubernetes/productcatalog/`.
- The Kubernetes cluster is already running.
- An Ingress controller is installed in the cluster.
- You own or plan to purchase a domain name.

Replace example values such as the repository name, domain, image name, and AWS region with your actual values.

---

## Table of contents

1. [Route 53 and custom domain setup](#1-route-53-and-custom-domain-setup)
2. [CI/CD fundamentals](#2-cicd-fundamentals)
3. [GitHub Actions overview](#3-github-actions-overview)
4. [Create the Product Catalog CI workflow](#4-create-the-product-catalog-ci-workflow)
5. [Test the GitHub Actions workflow](#5-test-the-github-actions-workflow)
6. [GitOps fundamentals](#6-gitops-fundamentals)
7. [Install Argo CD](#7-install-argo-cd)
8. [Access the Argo CD dashboard safely](#8-access-the-argo-cd-dashboard-safely)
9. [Create an Argo CD application](#9-create-an-argo-cd-application)
10. [Verify deployments in Kubernetes](#10-verify-deployments-in-kubernetes)
11. [Complete CI and GitOps flow](#11-complete-ci-and-gitops-flow)
12. [Important corrections and security practices](#12-important-corrections-and-security-practices)

---

## 1. Route 53 and custom domain setup

### What is Amazon Route 53?

Amazon Route 53 is an AWS service used for DNS (Domain Name System) management.

DNS translates a human-readable domain name, such as `shop.example.com`, into the address of the server or load balancer that serves the application.

For a Kubernetes application, the usual request path is:

```text
User's browser
      |
      | https://shop.example.com
      v
Amazon Route 53
      |
      | DNS lookup
      v
Ingress Load Balancer
      |
      v
Kubernetes Ingress
      |
      v
Kubernetes Service
      |
      v
Product Catalog Pods
```

### Step 1: Purchase or register a domain

1. Sign in to the AWS Management Console.
2. Open **Route 53**.
3. Open **Registered domains**.
4. Search for an available domain.
5. Register the domain and complete the registration process.

You can also purchase a domain through another registrar. If you do that, you can still use Route 53 for DNS hosting by updating the registrar's nameservers to the Route 53 hosted-zone nameservers.

### Step 2: Create a hosted zone

A hosted zone contains the DNS records for a domain.

1. Open Route 53.
2. Select **Hosted zones**.
3. Choose **Create hosted zone**.
4. Enter your domain, for example `example.com`.
5. Select **Public hosted zone**.
6. Create the hosted zone.

Route 53 creates a set of authoritative nameservers for the hosted zone. If your domain is registered elsewhere, copy these nameservers into your domain registrar's DNS settings.

### Step 3: Find the Ingress load balancer address

Check the Ingress resources:

```bash
# List Ingress resources across all namespaces.
kubectl get ingress -A

# Inspect a particular Ingress and its load balancer address.
kubectl describe ingress <ingress-name> -n <namespace>
```

You can also inspect the Ingress controller's Service:

```bash
# Find Services in the Ingress controller namespace.
kubectl get svc -n <ingress-controller-namespace>
```

For a cloud-managed Ingress controller, the Ingress status or controller Service may show a load balancer hostname.

**Important:** A Kubernetes Ingress resource does not create a load balancer by itself. You need a functioning Ingress controller, such as AWS Load Balancer Controller, NGINX Ingress Controller, or another supported controller. The controller and its configuration determine how the external load balancer is provisioned.

### Step 4: Point the domain to the Ingress load balancer

In the Route 53 hosted zone, create a DNS record for your application.

For an AWS load balancer:
- For the root domain, such as `example.com`, use an appropriate Route 53 **Alias** record when supported.
- For a subdomain, such as `shop.example.com`, use an Alias record where supported, or a CNAME record pointing to the load balancer DNS name.
- Do not create a CNAME record at the zone apex (root domain).

The record should resolve to the load balancer created for the Ingress controller. Do not point the domain directly to a Pod IP because Pod IPs are internal and can change.

### Step 5: Configure the host in ingress.yaml

Example Ingress manifest:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: product-catalog-ingress
  namespace: default
spec:
  ingressClassName: nginx
  rules:
    - host: shop.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: product-catalog
                port:
                  number: 8088
```

Explanation:
- `apiVersion`: Kubernetes API version for Ingress resources.
- `kind`: Declares that this resource is an Ingress.
- `metadata.name`: Name of the Ingress resource.
- `metadata.namespace`: Namespace where the Ingress is created.
- `ingressClassName`: Selects the Ingress controller that should handle this resource. Use the class configured in your cluster.
- `rules.host`: Domain name that users will access.
- `paths`: Defines which URL paths should be routed.
- `pathType: Prefix`: Matches the specified path and its subpaths.
- `backend.service.name`: Kubernetes Service receiving the traffic.
- `backend.service.port.number`: Port exposed by that Service.

The Service name and port must match your actual Kubernetes Service. The example assumes a Service named `product-catalog` that exposes port `8088`.

### Step 6: Configure HTTPS

DNS alone does not provide HTTPS. Configure TLS on the Ingress, commonly using cert-manager with a certificate issuer or an AWS certificate and a compatible Ingress/load-balancer setup.

A typical Ingress TLS section looks like this:

```yaml
spec:
  tls:
    - hosts:
        - shop.example.com
      secretName: product-catalog-tls
```

The referenced TLS Secret must exist in the same namespace as the Ingress. The exact certificate setup depends on your Ingress controller and certificate management approach.

---

## 2. CI/CD fundamentals

### What is CI?

CI stands for **Continuous Integration**.

It automates checks whenever developers push code or open/update a pull request.

Typical CI activities:
1. Check out the source code.
2. Install the required language/runtime.
3. Run unit tests.
4. Run static code analysis or linting.
5. Build the application.
6. Build a Docker image.
7. Scan the image for vulnerabilities.
8. Push the image to a container registry.
9. Update the Kubernetes deployment manifest with the new image tag.

The exact pipeline can vary. In a GitOps design, CI updates the desired image version in Git; Argo CD performs the deployment.

### What is CD?

CD can mean **Continuous Delivery** or **Continuous Deployment**.

- **Continuous Delivery:** Changes are automatically prepared and validated, but production deployment may require approval.
- **Continuous Deployment:** Validated changes are automatically deployed without a manual approval step.

With Argo CD, the CD process usually works by watching Kubernetes manifests in Git and synchronizing the cluster to match those manifests.

### CI and CD difference

| CI | CD with GitOps |
|---|---|
| Validates code changes | Deploys the desired application state |
| Runs tests and linting | Watches Kubernetes manifests in Git |
| Builds the application | Synchronizes manifests with the cluster |
| Builds and scans Docker images | Reconciles actual cluster state |
| Pushes images to a registry | Applies the desired configuration |

### Typical pipeline

```text
Developer
   |
   | Push code / Open Pull Request
   v
GitHub Repository
   |
   v
GitHub Actions - CI
   |
   +--> Checkout source code
   |
   +--> Unit tests
   |
   +--> Static code analysis
   |
   +--> Build application
   |
   +--> Build Docker image
   |
   +--> Scan Docker image
   |
   +--> Push image to registry
   |
   +--> Update Kubernetes manifest in Git
                         |
                         v
                  Git repository
                         |
                         v
                      Argo CD
                         |
                         v
                   Kubernetes
```

---

## 3. GitHub Actions overview

### What is GitHub Actions?

GitHub Actions is a CI/CD automation platform integrated with GitHub. It runs workflows in response to repository events, such as pushes and pull requests.

### Workflow directory

GitHub Actions workflow files must be stored inside:

```text
.github/
└── workflows/
    └── ci.yaml
```

The workflow file contains instructions that tell GitHub Actions what jobs and steps to execute.

### Important workflow terms

| Term | Meaning |
|---|---|
| `name` | Name displayed for the workflow. |
| `on` | Events that trigger the workflow. |
| `push` | Runs when commits are pushed. |
| `pull_request` | Runs when a pull request event occurs. |
| `jobs` | Groups of work executed by the workflow. |
| `runs-on` | Runner machine used for a job. |
| `steps` | Individual tasks inside a job. |
| `uses` | Runs a reusable Action. |
| `run` | Executes shell commands. |
| `needs` | Makes a job wait for another job to finish successfully. |
| `secrets` | Stores sensitive values securely in GitHub. |

### What does checkout do?

```yaml
- name: Checkout code
  uses: actions/checkout@v4
```

`actions/checkout` downloads/checks out the repository contents into the GitHub Actions runner so later steps can build and test the code.

### What is a GitHub Actions runner?

A runner is the machine that executes workflow jobs.

For example:

```yaml
runs-on: ubuntu-latest
```

This tells GitHub Actions to run the job on a GitHub-hosted Ubuntu runner.

---

## 4. Create the Product Catalog CI workflow

Create this file:

```text
.github/workflows/ci.yaml
```

The following workflow:
- Runs build, unit-test, and lint checks for pull requests targeting `main`.
- Builds and pushes a Docker image after code is pushed to `main`.
- Uses a unique GitHub run ID as the image tag.
- Updates the Kubernetes Deployment manifest in Git.
- Lets Argo CD detect the manifest change and deploy it.

### GitHub repository secrets

Before running the workflow, open:

**GitHub repository → Settings → Secrets and variables → Actions → New repository secret**

Create these secrets:

| Secret | Value |
|---|---|
| `DOCKER_USERNAME` | Your Docker Hub username |
| `DOCKER_TOKEN` | A Docker Hub access token |

The workflow uses the built-in `GITHUB_TOKEN` to commit the manifest update. The workflow permissions below grant it repository content write access.

### Complete ci.yaml

```yaml
name: product-catalog-ci

# Run validation for pull requests targeting main.
# Build and publish the Docker image only after code is pushed to main.
# Ignore manifest-only commits to avoid starting another CI run
# when this workflow updates the Kubernetes image tag.
on:
  pull_request:
    branches:
      - main
    paths-ignore:
      - "kubernetes/productcatalog/deploy.yaml"

  push:
    branches:
      - main
    paths-ignore:
      - "kubernetes/productcatalog/deploy.yaml"

# Allow the workflow to read the repository and update the manifest.
permissions:
  contents: write

jobs:

  # ------------------------------------------------------------
  # JOB 1: BUILD AND UNIT TEST
  # ------------------------------------------------------------
  build:
    name: Build and Unit Tests
    runs-on: ubuntu-latest

    steps:
      # Download the repository source code into the runner.
      - name: Checkout code
        uses: actions/checkout@v4

      # Install Go 1.22.
      - name: Setup Go
        uses: actions/setup-go@v5
        with:
          go-version: "1.22"

      # Download dependencies and compile the Product Catalog service.
      - name: Build
        working-directory: src/product-catalog
        run: |
          go mod download
          go build -o product-catalog-service main.go

      # Run all Go unit tests in the service module.
      - name: Unit Tests
        working-directory: src/product-catalog
        run: go test ./...

  # ------------------------------------------------------------
  # JOB 2: STATIC CODE ANALYSIS
  # ------------------------------------------------------------
  code-quality:
    name: Static Code Analysis
    runs-on: ubuntu-latest

    steps:
      # Download the repository source code into the runner.
      - name: Checkout code
        uses: actions/checkout@v4

      # Run golangci-lint against the Product Catalog Go module.
      - name: Run golangci-lint
        uses: golangci/golangci-lint-action@v6
        with:
          version: v1.55.2
          working-directory: src/product-catalog

  # ------------------------------------------------------------
  # JOB 3: BUILD AND PUSH DOCKER IMAGE
  # ------------------------------------------------------------
  docker:
    name: Build and Push Docker Image
    runs-on: ubuntu-latest

    # Run only after build/tests and code-quality checks succeed.
    needs:
      - build
      - code-quality

    # Do not publish images for pull requests.
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'

    steps:
      # Download the repository source code.
      - name: Checkout code
        uses: actions/checkout@v4

      # Configure Docker Buildx for building container images.
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      # Authenticate with Docker Hub using GitHub repository secrets.
      - name: Login to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_TOKEN }}

      # Build the Product Catalog Docker image and push it to Docker Hub.
      # The GitHub run ID provides a unique image tag for this workflow run.
      - name: Build and Push Image
        uses: docker/build-push-action@v6
        with:
          context: src/product-catalog
          file: src/product-catalog/Dockerfile
          push: true
          tags: ${{ secrets.DOCKER_USERNAME }}/product-catalog:${{ github.run_id }}

  # ------------------------------------------------------------
  # JOB 4: UPDATE KUBERNETES MANIFEST
  # ------------------------------------------------------------
  updatek8s:
    name: Update Kubernetes Image Tag
    runs-on: ubuntu-latest

    # Update the manifest only after the Docker image is pushed.
    needs: docker

    steps:
      # Check out the latest main branch using the workflow token.
      - name: Checkout main branch
        uses: actions/checkout@v4
        with:
          ref: main
          token: ${{ secrets.GITHUB_TOKEN }}

      # Replace the image in the Product Catalog Deployment manifest.
      - name: Update image tag
        env:
          DOCKER_USERNAME: ${{ secrets.DOCKER_USERNAME }}
          IMAGE_TAG: ${{ github.run_id }}
        run: |
          sed -i "s|image: .*|image: ${DOCKER_USERNAME}/product-catalog:${IMAGE_TAG}|" kubernetes/productcatalog/deploy.yaml

      # Commit and push the updated manifest to main.
      - name: Commit and push manifest
        run: |
          git config user.name "github-actions[bot]"
          git config user.email "41898282+github-actions[bot]@users.noreply.github.com"

          git add kubernetes/productcatalog/deploy.yaml

          if git diff --cached --quiet; then
            echo "No manifest changes to commit."
            exit 0
          fi

          git commit -m "[CI]: Update Product Catalog image tag"
          git push origin HEAD:main
```

### Important workflow notes

1. The `build` and `code-quality` jobs can run in parallel because neither depends on the other.
2. The `docker` job waits for both jobs to succeed.
3. The `updatek8s` job waits for the Docker image to be pushed.
4. Pull requests run validation but do not publish Docker images.
5. The workflow updates the manifest in Git. Argo CD is responsible for applying that change to Kubernetes.
6. `paths-ignore` prevents manifest-only commits from starting another workflow run.
7. The Docker image tag must match the tag written into the Deployment manifest.

**Image scanning:** This example does not yet include a vulnerability-scanning step. Add a scanner such as Trivy before publishing or deploying the image if image scanning is required by your pipeline.

**Lint version:** Ensure the selected golangci-lint version supports the Go version and lint configuration used by your project. Update the version if necessary.

**Repository layout:** The paths in this example assume that `src/product-catalog` is a standalone Go module and that `main.go` is at that location. Adjust the build command if your source layout differs.

---

## 5. Test the GitHub Actions workflow

### Step 1: Open your project directory

```bash
# Move to the repository directory.
cd /e/devops-user-handson
```

### Step 2: Create a new branch

```bash
# Create a new branch and switch to it.
git checkout -b githubcicheck
```

### Step 3: Make a small code change

Make a harmless change to a comment or another safe part of:

```text
src/product-catalog/main.go
```

### Step 4: Check and commit your changes

```bash
# Check which files have changed.
git status

# Stage all changes.
git add .

# Commit the changes.
git commit -m "chore: verify GitHub Actions workflow"
```

### Step 5: Push the branch to GitHub

```bash
# Push the new branch to the remote repository.
git push -u origin githubcicheck
```

### Step 6: Create a pull request

1. Open your GitHub repository.
2. Select **Compare & pull request**.
3. Set the base branch to `main`.
4. Set the compare branch to `githubcicheck`.
5. Create the pull request.
6. Open the **Actions** tab.
7. Check whether the build, unit-test, and code-quality jobs pass.

After validation succeeds, merge the pull request into `main`.

The push to `main` starts the Docker build/push and Kubernetes manifest update jobs.

### Expected workflow

```text
Feature branch
      |
      v
Pull Request to main
      |
      v
Build + Unit Tests + Lint
      |
      v
Pull Request checks pass
      |
      v
Merge into main
      |
      v
Build Docker image
      |
      v
Push image to Docker Hub
      |
      v
Update Kubernetes Deployment manifest
      |
      v
Commit manifest change to Git
      |
      v
Argo CD detects the change
```

---

## 6. GitOps fundamentals

### What is GitOps?

GitOps is an approach to managing and deploying infrastructure and applications using Git as the source of truth.

In GitOps:
- Desired Kubernetes configuration is stored in a Git repository.
- A GitOps controller continuously checks the repository.
- The controller compares the desired state in Git with the actual state in Kubernetes.
- If the states differ, the controller can synchronize the cluster to the desired state.

### What is Argo CD?

Argo CD is a declarative GitOps continuous delivery tool for Kubernetes.

It monitors a Git repository containing Kubernetes manifests or Helm/Kustomize configuration and synchronizes the desired application state with a Kubernetes cluster.

### GitOps workflow

```text
Developer
    |
    v
GitHub Repository
    |
    v
GitHub Actions (CI)
    |
    +--> Test and build application
    |
    +--> Build and push Docker image
    |
    +--> Update Kubernetes manifest
    |
    v
Git repository (desired state)
    |
    v
Argo CD
    |
    | Detects manifest changes
    |
    v
Kubernetes Cluster
    |
    v
Application Pods
```

### GitOps advantages

**1. Git as the source of truth**

The Git repository stores the desired application configuration. Changes can be reviewed and tracked through commits and pull requests.

**2. Continuous monitoring**

Argo CD monitors the configured Git repository and detects changes to the desired state.

**3. Automatic synchronization**

When automated sync is enabled, Argo CD can apply changes from Git to Kubernetes without a manual deployment command.

**4. State reconciliation**

Argo CD compares the desired state in Git with the live state in Kubernetes. It can correct supported differences when synchronization and self-healing are configured.

**5. Auditability and rollback**

Git history shows who changed the manifests and when. Reverting a Git change can restore an earlier desired configuration, subject to the deployment setup.

### Other GitOps tools

| Tool | Purpose |
|---|---|
| Argo CD | GitOps continuous delivery for Kubernetes |
| Flux CD | GitOps toolkit for keeping Kubernetes clusters synchronized with Git |
| Jenkins X | CI/CD platform with Kubernetes and GitOps-oriented workflows |

---

## 7. Install Argo CD

Connect to the machine or environment from which you administer your Kubernetes cluster. Ensure `kubectl` is configured to access the intended cluster.

### Step 1: Create the Argo CD namespace

```bash
# Create a dedicated namespace for Argo CD.
kubectl create namespace argocd
```

### Step 2: Install Argo CD

```bash
# Install Argo CD components into the argocd namespace.
kubectl apply -n argocd --server-side --force-conflicts \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

This command downloads and applies the official Argo CD installation manifests.

For production, consider pinning the installation manifest to a specific tested Argo CD release instead of tracking the moving `stable` URL.

### Step 3: Check Argo CD Pods

```bash
# List Pods running in the argocd namespace.
kubectl get pods -n argocd
```

Wait until the required Pods are ready.

### Step 4: Check Argo CD Services

```bash
# List Services in the argocd namespace.
kubectl get svc -n argocd
```

By default, `argocd-server` is commonly exposed as a ClusterIP Service, which is reachable only inside the cluster network.

### Step 5: Expose Argo CD

For a quick lab, you can use port forwarding:

```bash
# Forward local port 8080 to the Argo CD server Service.
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

Open:

```text
https://localhost:8080
```

For a longer-lived or production setup, expose Argo CD through a properly configured Ingress or load balancer with TLS, access controls, and network restrictions.

**Avoid changing `argocd-server` to a public LoadBalancer without considering security, TLS, and access restrictions.**

---

## 8. Access the Argo CD dashboard safely

### Step 1: Retrieve the initial admin password

```bash
# Read the initial admin password Secret.
kubectl get secret argocd-initial-admin-secret \
  -n argocd \
  -o jsonpath="{.data.password}" | base64 --decode

# Print a newline after the decoded password.
echo
```

The initial username is:

```text
admin
```

Use the password returned by the command. Do not copy passwords into Git repositories, documentation, screenshots, or chat messages.

### Step 2: Log in

1. Open the Argo CD dashboard URL.
2. Enter username `admin`.
3. Enter the retrieved initial password.
4. Change the initial password promptly.

You can change the password using the Argo CD CLI after logging in:

```bash
# Change the password for the currently logged-in Argo CD user.
argocd account update-password
```

### Important security action

If an initial admin password has previously been shared, committed, or stored in an exposed document, treat it as compromised. Change it immediately. Base64 encoding is reversible and does not protect a password.

---

## 9. Create an Argo CD application

An Argo CD Application tells Argo CD:
- Which Git repository contains the desired configuration.
- Which branch, tag, or commit to monitor.
- Which directory contains Kubernetes manifests.
- Which Kubernetes cluster and namespace should receive the resources.

### Step 1: Open the Argo CD dashboard

Log in to the Argo CD dashboard.

### Step 2: Create a new application

Select **New App** and provide values similar to these:

| Field | Example value |
|---|---|
| Application Name | `product-catalog` |
| Project | `default` |
| Sync Policy | `Automatic` for an automated lab setup |
| Repository URL | Your GitHub repository URL |
| Revision | `main` |
| Path | `kubernetes/productcatalog` |
| Cluster | The intended Kubernetes cluster |
| Namespace | `default` |

Use your actual repository URL and target namespace.

### Step 3: Configure synchronization

For an automated lab setup:
- Enable **Auto-Sync** so Argo CD applies changes found in Git.
- Consider **Prune** to remove resources that are deleted from Git, but enable it only when you understand the impact.
- Consider **Self Heal** to let Argo CD correct supported live changes that differ from Git.

For production, review pruning, self-healing, sync windows, approvals, and resource ownership before enabling them.

### Step 4: Create the application

Create the application and inspect its status.

Common Argo CD application states:

| Status | Meaning |
|---|---|
| Synced | Live resources match the desired Git state. |
| OutOfSync | Live resources differ from the desired Git state. |
| Healthy | The application resources are reporting healthy status. |
| Progressing | Resources are still being created or updated. |
| Degraded | One or more resources are unhealthy. |

---

## 10. Verify deployments in Kubernetes

After Argo CD synchronizes the new manifest, verify the Kubernetes resources.

```bash
# List Deployments in the current namespace.
kubectl get deployments

# List ReplicaSets in the current namespace.
kubectl get replicasets

# List Pods in the current namespace.
kubectl get pods

# Watch the Deployment rollout.
kubectl rollout status deployment/<deployment-name>

# Display the image currently configured in a Deployment.
kubectl get deployment <deployment-name> \
  -o jsonpath='{.spec.template.spec.containers[*].image}'

# Print a newline after the image output.
echo
```

To inspect a specific ReplicaSet:

```bash
# List ReplicaSets and identify the one created by the Deployment.
kubectl get rs

# Inspect a particular ReplicaSet.
kubectl describe rs <replicaset-name>
```

To inspect a Deployment:

```bash
# Display detailed information about a Deployment.
kubectl describe deployment <deployment-name>
```

Use the actual Deployment and ReplicaSet names returned by `kubectl get`. Do not edit a ReplicaSet manually to deploy a new image when Argo CD manages the application. Update the desired manifest in Git and let Argo CD synchronize it.

---

## 11. Complete CI and GitOps flow

The overall process works as follows:

1. A developer changes the Product Catalog source code.
2. The developer pushes a branch and opens a pull request.
3. GitHub Actions checks out the code.
4. GitHub Actions runs unit tests and static code analysis.
5. The pull request is merged into `main` after checks pass.
6. GitHub Actions builds the Docker image.
7. GitHub Actions pushes the image to Docker Hub with a unique tag.
8. GitHub Actions updates the image tag in the Kubernetes Deployment manifest.
9. The updated manifest is committed to Git.
10. Argo CD detects the manifest change.
11. Argo CD synchronizes the desired state with the Kubernetes cluster.
12. Kubernetes performs the Deployment rollout and starts Pods using the new image.

### CI vs GitOps CD

```text
                  CONTINUOUS INTEGRATION
                  ----------------------
Developer
   |
   v
GitHub Pull Request
   |
   v
Build + Unit Tests + Lint
   |
   v
Merge to main
   |
   v
Docker Build + Image Scan
   |
   v
Push Image to Registry
   |
   v
Update Kubernetes Manifest
   |
   v
Commit Manifest to Git
                  |
                  v
                  GITOPS CD
                  ----------
               Argo CD
                  |
                  v
          Detect Git changes
                  |
                  v
          Reconcile Kubernetes
                  |
                  v
          Updated Application
```

---

## 12. Important corrections and security practices

### Correct terminology

- **CI:** Continuous Integration.
- **CD:** Continuous Delivery or Continuous Deployment.
- **GitOps:** An operating model where Git stores the desired state and a controller reconciles the cluster to that state.
- **Argo CD:** A GitOps continuous delivery controller for Kubernetes.
- **Ingress:** A Kubernetes API resource that defines HTTP/HTTPS routing rules. It requires an Ingress controller to implement those rules.

### Important security practices

1. Never commit AWS access keys, Docker tokens, Kubernetes credentials, or Argo CD passwords to Git.
2. Store CI credentials in GitHub Actions Secrets.
3. Use least-privilege permissions for GitHub tokens and cloud IAM roles.
4. Do not expose the Argo CD admin dashboard publicly without TLS and access controls.
5. Rotate any credential that has been exposed.
6. Scan Docker images for known vulnerabilities before deployment.
7. Avoid manually editing live Kubernetes resources when Argo CD manages them. Change Git instead.
8. Review manifest changes before merging them into the deployment branch.
9. Use immutable image tags, such as commit SHAs or unique build IDs, instead of relying only on `latest`.
10. Pin third-party GitHub Actions to reviewed versions or commit SHAs for stronger supply-chain security.

### Useful commands summary

```bash
# Check the current Kubernetes context.
kubectl config current-context

# List all namespaces.
kubectl get namespaces

# List Pods in the Argo CD namespace.
kubectl get pods -n argocd

# List Argo CD Services.
kubectl get svc -n argocd

# Forward local port 8080 to the Argo CD server.
kubectl port-forward svc/argocd-server -n argocd 8080:443

# Retrieve the initial Argo CD admin password.
kubectl get secret argocd-initial-admin-secret -n argocd \
  -o jsonpath="{.data.password}" | base64 --decode
echo

# List application Deployments.
kubectl get deployments -A

# List ReplicaSets.
kubectl get rs -A

# List Ingress resources.
kubectl get ingress -A

# Inspect a Deployment.
kubectl describe deployment <deployment-name> -n <namespace>

# Check the rollout status.
kubectl rollout status deployment/<deployment-name> -n <namespace>
```

---

## Final understanding

- **Route 53** maps your domain name to the external endpoint serving your application.
- **Ingress** routes incoming HTTP/HTTPS traffic to Kubernetes Services.
- **GitHub Actions** automates code validation, image building, and image publishing.
- **Docker Hub** stores the built container images.
- **Kubernetes manifests in Git** describe the desired deployment configuration.
- **Argo CD** watches those manifests and synchronizes the Kubernetes cluster with the desired state.

The key GitOps principle is: **make deployment changes in Git, and let Argo CD apply them to Kubernetes.**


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
