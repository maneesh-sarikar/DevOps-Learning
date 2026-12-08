# DevOps Automation and Infrastructure as Code: Working with Infrastructure as Code

**Date:** 08 Dec 2026  
**Topic:** Infrastructure as Code (IaC) with Terraform & Docker  

---

## 🎯 Objective 1: Working with Terraform

Terraform is an Infrastructure as Code (IaC) tool that lets you build, change, and version infrastructure safely and efficiently—including low-level components (compute instances, storage, networking) and high-level components (DNS entries, SaaS features).

### 1. Environment Verification
Open the terminal program on the desktop and verify the Terraform CLI, Docker CLI, and local Docker daemon:

```bash
terraform -v
# Expected output: Terraform v 1.11.2 on linux_amd64

docker -v
# Expected output: Docker version 26.1.3 build 26.1.3-0ubuntu1~22.04.1

docker run hello-world
```
> **Note:** This lab utilizes Docker and a local Docker provider (`local/docker`) for the resources it provisions. Ensure Docker is running properly before Terraform provisions containers.

### 2. Project Initialization
Create a project directory, navigate into it, and open VSCode:

```bash
mkdir infrastructure && cd infrastructure
code .
```
* **Command Breakdown:**
  * `mkdir infrastructure` — Creates the working directory.
  * `cd infrastructure` — Navigates into the directory.
  * `&&` — Chains both commands together so the second executes if the first succeeds.
  * `code .` — Opens VSCode in the current directory (select **Yes, I Trust the authors** on the trust dialog).

### 3. Configuring the Local Docker Provider
Create `main.tf` in the `infrastructure` directory and add the provider configuration:

```hcl
terraform {
  required_providers {
    docker = {
      source  = "local/docker"
      version = "3.0.2"
    }
  }
}

provider "docker" {}
```

Save `main.tf` and initialize the Terraform working directory:

```bash
terraform init
```
* **What `terraform init` does:**
  * Configures necessary providers for use (searches for and installs `local/docker` into `.terraform/`).
  * Generates `.terraform/` (provider executables) and `.terraform.lock.hcl` (provider version lockfile). If deleted or modified, re-running `terraform init` restores them.
  * *Note:* In the offline lab environment, a warning is printed because Terraform cannot reach the internet to verify the provider signature.

### 4. Defining Data Sources & Container Resources
Add the pre-existing Docker image `data` source and `docker_container` `resource` to `main.tf`:

```hcl
data "docker_image" "flask" {
  name = "athielking/ps-flask-api"
}

resource "docker_container" "flask_container" {
  name  = "lab-api"
  image = data.docker_image.flask.id

  ports {
    internal = 8080
    external = 8080
  }
}
```
* **Configuration Analysis:**
  * `data "docker_image" "flask"` — Instructs Terraform to read properties of a pre-existing, pre-pulled Docker image (`athielking/ps-flask-api`) without managing its lifecycle.
  * `resource "docker_container" "flask_container"` — Declares a managed container instance named `lab-api` referencing `data.docker_image.flask.id` dynamically instead of hard-coding image IDs.

### 5. Planning, Applying, and Verifying
Preview the execution plan, apply the changes, and inspect running containers:

```bash
terraform plan
terraform apply
# Type 'yes' at the confirmation prompt
```
* **Expected Apply Output:**
  ```text
  docker_container.flask_container: Creating...
  docker_container.flask_container: Creation complete after 0s [id=214bbabe227b4234bd1580e52e44d84d89ecdcc7fa24886f168f8d2f549d17cc]
  Apply complete! Resources: 1 added, 0 changed, 0 destroyed.
  ```
* **Key Concepts:**
  * `terraform plan` compares `main.tf` against Terraform's internal state (`terraform.tfstate`) as a dry run. Only 1 resource is created because `data` blocks are read-only.
  * `terraform apply` executes the proposed changes after approval and updates the state file.

Verify the running container:

```bash
docker container ls
```
```text
CONTAINER ID   IMAGE          COMMAND                  CREATED         STATUS         PORTS                    NAMES
2a27c2c8cc4a   f95d0ee1a364   "/bin/sh -c 'exec gu…"   7 seconds ago   Up 4 seconds   0.0.0.0:8080->8080/tcp   lab-api
```

---

## 🌐 Objective 2: Expanding the Terraform Configuration (Nginx Reverse Proxy)

In this phase, we expand the infrastructure by placing an **Nginx** reverse proxy in front of the Flask API container over a custom user-defined Docker bridge network.

### 1. Testing the Direct API Endpoint
```bash
curl localhost:8080/ping
# Expected output: Container IP address (e.g., 172.17.0.2)
```
> **Note:** The Flask API source code lives in `~/src/flask-api`. Its `/ping` endpoint returns the container's IP address.

### 2. Adding the Nginx Image and Container
Add the `nginx` image data source and container resource to `main.tf`:

```hcl
data "docker_image" "nginx" {
  name = "nginx"
}

resource "docker_container" "nginx" {
  name  = "nginx"
  image = data.docker_image.nginx.id

  ports {
    internal = 80
    external = 80
  }
}
```

Apply without an interactive prompt and verify both containers are running:

```bash
terraform apply --auto-approve
docker container ls
```
```text
CONTAINER ID   IMAGE          COMMAND                  CREATED         STATUS         PORTS                    NAMES
382ecaa7e521   f95d0ee1a364   "/bin/sh -c 'exec gu…"   7 minutes ago   Up 6 minutes   0.0.0.0:8080->8080/tcp   lab-api
35333a5d0eb6   b52e0b094bc0   "/docker-entrypoint.…"   7 minutes ago   Up 6 minutes   0.0.0.0:80->80/tcp       nginx
```

### 3. Configuring Custom Docker Networking & Nginx Volume Mount
Add a `docker_network` resource named `psnet`, attach both containers using `networks_advanced`, and bind-mount `/home/pslearner/src/nginx/nginx.conf` into the `nginx` container.

#### Complete Final `main.tf` Configuration:
```hcl
terraform {
  required_providers {
    docker = {
      source  = "local/docker"
      version = "3.0.2"
    }
  }
}

provider "docker" {}

data "docker_image" "flask" {
  name = "athielking/ps-flask-api"
}

data "docker_image" "nginx" {
  name = "nginx"
}

resource "docker_network" "ps_net" {
  name = "psnet"
}

resource "docker_container" "flask_container" {
  name  = "lab-api"
  image = data.docker_image.flask.id

  ports {
    internal = 8080
    external = 8080
  }

  networks_advanced {
    name = docker_network.ps_net.id
  }
}

resource "docker_container" "nginx" {
  name  = "nginx"
  image = data.docker_image.nginx.id

  ports {
    internal = 80
    external = 80
  }

  networks_advanced {
    name = docker_network.ps_net.id
  }

  volumes {
    container_path = "/etc/nginx/nginx.conf"
    host_path      = "/home/pslearner/src/nginx/nginx.conf"
  }
}
```

### 4. Applying Network Changes & Verifying Reverse Proxy
Apply the updated configuration (adding `networks_advanced` and `volumes` forces container replacement):

```bash
terraform apply --auto-approve
```

Verify the `psnet` bridge network exists:

```bash
docker network ls
```
```text
NETWORK ID     NAME      DRIVER    SCOPE
12b6a3dfcaf7   bridge    bridge    local
0ef88d3142cd   host      host      local
6efe2b808515   none      null      local
21ebf10c778c   psnet     bridge    local
```

Inspect the custom Nginx reverse proxy configuration (`~/src/nginx/nginx.conf`):
```nginx
events {}

http {
    upstream psapp {
        server lab-api:8080;
    }

    server {
        listen 80;

        location / {
            proxy_pass http://psapp;
        }
    }
}
```

Test routing through Nginx on default HTTP port 80:

```bash
curl localhost/ping
# Expected output: IP address of lab-api on the psnet network (e.g., 172.18.0.3)
```

---

## 🚀 Objective 3: Final Challenge Notes (Unguided Exploration)

* **Configuring Multiple Backend Containers (Load Balancing):**
  1. Scale `flask_container` in `main.tf` using `count = 2` and `name = "lab-api-${count.index}"` (removing static host port `8080` to prevent host port collisions).
  2. Update the `upstream psapp` block in `~/src/nginx/nginx.conf` to list `server lab-api-0:8080;` and `server lab-api-1:8080;`.
  3. Run `terraform apply --auto-approve` and `docker restart nginx`, then run `curl localhost/ping` repeatedly to observe round-robin load balancing across container IPs.
* **Inspecting Webserver Source Code:**
  * Backend Flask application code is available at `~/src/flask-api`.
