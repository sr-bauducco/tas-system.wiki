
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