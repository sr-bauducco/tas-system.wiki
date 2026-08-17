
# GoalD TAS: Cloud-Native Developer Environment Setup

This guide provisions a local Ubuntu environment to compile, orchestrate, and observe the distributed Tele Assistance System (TAS). By the end of this runbook, you will have a fully reactive, cloud-native MAPE-K architecture running on your machine, leveraging Spring Boot 3, Spring WebFlux, and Docker.

## Target Deployment Topology

Before installing the toolkit, review the target distributed architecture we are about to compile and launch. We strictly separate API definitions from implementation bundles, moving away from legacy OSGi shared-memory contexts into isolated, containerized network processes.

<img width="6368" height="2520" alt="image" src="https://github.com/user-attachments/assets/8978cd87-e600-48df-b875-3f7e69be78d8" />

### Step 1: Core OS Dependencies

Open your terminal. We will start by updating the package index and installing the core network and build utilities required to handle distributed tracing and JSON payload inspections.

``` 
sudo apt update && sudo apt upgrade -y

sudo apt install -y \
    build-essential \
    curl \
    wget \
    git \
    jq \
    unzip \
    zip \
    ca-certificates \
    gnupg \
    lsb-release \
    net-tools \
    htop
```
### Step 2: The Containerization Engine (Docker)
To truly evaluate GoalD's variability over a network, we must run the microservices as isolated containers. This prevents port collisions and enforces strict network boundaries. The fast read/write speeds of your 1TB NVMe drive will ensure that Docker image layers compile and cache rapidly during iterative development.  Add Docker's Official GPG Key & Repository:
1. Add Docker's Official GPG Key & Repository:

```
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt update
```

2. Install Docker Engine & Compose:
```
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```
3. Configure Non-Root Execution:
```
sudo usermod -aG docker $USER
newgrp docker
```
### Step 3: The Reactive Runtime (SDKMAN! & Java 17)
Spring Boot 3.0 is built on Spring Framework 6.0, which mandates Java 17 as the absolute minimum baseline runtime. We will use SDKMAN! to isolate our JVM toolchains from the OS-level package managers.
1. Install SDKMAN!:
```
curl -s "https://get.sdkman.io" | bash
source "$HOME/.sdkman/bin/sdkman-init.sh"
```
2. Provision Eclipse Temurin JDK 17 & Maven:
```
sdk install java 17.0.10-tem
sdk default java 17.0.10-tem
sdk install maven
```
### Step 4: Visual Studio Code Ideation
We will utilize Visual Studio Code's command-line interface to inject the exact extensions required to navigate the distributed Spring WebFlux architecture, visualize the GoalD flowcharts, and manage Docker containers.
```
# Core Java Language Support
code --install-extension vscjava.vscode-java-pack
code --install-extension vscjava.vscode-maven

# Spring Boot 3 Reactive Ecosystem
code --install-extension vmware.vscode-spring-boot
code --install-extension vscjava.vscode-spring-boot-dashboard

# DevOps & Modeling
code --install-extension ms-azuretools.vscode-docker
code --install-extension bierner.markdown-mermaid
code --install-extension rangav.vscode-thunder-client
```
### Step 5: System Acquisition & Compilation
With the toolchain primed, we will clone the TAS repository and compile the network contracts and autonomous agents. The api-definitions module will be compiled first to establish the strict ubiquitous language (DTOs and Interfaces) that the remaining microservices will implement.
```
# Clone the distributed TAS implementation
git clone https://github.com/sr-bauducco/tas-system.git
cd tas-system

# Compile the shared API contracts and all reactive microservices
mvn clean install
```
### Step 6: Orchestrating the MAPE-K Loop
To spin up the distributed environment, we rely on Docker Compose. Docker Compose uses a YAML file to describe the containers to be managed, allowing us to bring up the Service Registry, the API Gateway, and the domain microservices simultaneously.
```
# Execute the distributed system in detached mode
docker compose up -d

# Observe the boot sequence to ensure non-blocking startup
docker compose logs -f
```
### Step 7: Verifying Architectural Adaptation
To mathematically prove that the reactive pipelines are active and the MAPE-K loop is decentralizing decisions, we will issue a direct request to the API Gateway. Using Spring WebFlux, the system exposes non-blocking REST services that evaluate context before routing.
Open your terminal and fire an HTTP request to the Gateway, injecting the X-Target-Goal header to trigger the Means-End analysis:
```
curl -v -X POST http://localhost:8080/ \
  -H "Content-Type: application/json" \
  -H "X-Target-Goal: G8_AnalyzeData" \
  -d '{"patientId": "pt-101", "heartRate": 115}'
```