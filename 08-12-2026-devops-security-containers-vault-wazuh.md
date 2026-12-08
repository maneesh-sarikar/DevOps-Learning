# DevOps Security: Container Hardening, Secrets Management & Runtime Monitoring

**Date:** 08 Dec 2026  
**Lab:** DevOps Security (Pluralsight Hands-On Lab)  
**Environment:** Ubuntu 22.04 LTS (`pslearner`)  
**Tools Covered:** Docker, Trivy, HashiCorp Vault & Vault Agent, Wazuh SIEM, Falco

---

## Overview
Hands-on practice securing containerized workloads across build time, runtime, secrets injection, and SIEM monitoring:
1. Reducing image attack surface and CVEs using base image upgrades and multi-stage builds.
2. Enforcing runtime container isolation (dropping Linux capabilities, read-only filesystems, CPU limits, non-root users).
3. Eliminating hardcoded credentials via environment variables and dynamic secret injection with HashiCorp Vault Agent.
4. Integrating Falco runtime alerts into Wazuh SIEM and simulating container incident response.
5. Auditing legacy base images for known CVEs.

---

## Initial Environment Setup
Verify that background provisioning has finished before starting the exercises:
```bash
status
# Wait until output displays: SYSTEM COMPLETE
```

---

## Objective 1: Create Secure Containers
**Goal:** Reduce image attack surface and CVE count by upgrading base images and switching to a minimal multi-stage Alpine build.

### 1. Inspect Source & Build Initial Image (`0.0.1`)
```bash
cd ~/challenges/02
cat app/main.go
cat Dockerfile

docker build -t my-secure-app:0.0.1 .
docker images my-secure-app
trivy image --scanners vuln my-secure-app:0.0.1
```

### 2. Upgrade Base Image & Rebuild (`0.0.2`)
Updated `Dockerfile` from `golang:1.22-alpine` to `golang:1.24-alpine`:
```bash
sed -i 's/golang:1.22-alpine/golang:1.24-alpine/g' Dockerfile
docker build -t my-secure-app:0.0.2 .
trivy image --scanners vuln my-secure-app:0.0.2
```

### 3. Build Minimal Multi-Stage Image (`0.0.3`)
Compiled the Go binary in a builder stage and copied only the static binary into a minimal `alpine` runtime stage:
```bash
cat Dockerfile-multistage
docker build -f Dockerfile-multistage -t my-secure-app:0.0.3 .
trivy image --scanners vuln my-secure-app:0.0.3
docker images my-secure-app
```
* **Result:** Image footprint dropped from **>250 MB** (`0.0.1`/`0.0.2`) to **~10 MB** (`0.0.3`), removing the entire Go toolchain and compiler binaries from the runtime attack surface.

---

## Objective 2: Run Containers Securely
**Goal:** Apply the principle of least privilege and resource controls to running containers.

### 1. Drop Unneeded Linux Capabilities
* **Insecure (`--privileged` allows mounting the host root filesystem):**
  ```bash
  docker run -it --rm --privileged busybox:1.37 /bin/sh
  mkdir -p /host_root && mount /dev/root /host_root
  ls -l /host_root/home/pslearner/challenges/02
  umount /host_root && exit
  ```
* **Hardened (`--cap-drop=ALL` blocks privileged host mounts):**
  ```bash
  docker run -it --rm --cap-drop=ALL --cap-add=NET_BIND_SERVICE busybox:1.37 /bin/sh
  mkdir -p /host_root && mount /dev/root /host_root
  # Output: mount: permission denied (are you root?)
  exit
  ```

### 2. Enforce a Read-Only Root Filesystem
* **Default (Writable):**
  ```bash
  docker run --rm -it busybox:1.37 /bin/sh
  echo "Hey PluralSight!" > /tmp/test.txt && cat /tmp/test.txt
  exit
  ```
* **Hardened (`--read-only` prevents unauthorized file writes/persistence):**
  ```bash
  docker run --rm --read-only -it busybox:1.37 /bin/sh
  echo "Hey PluralSight!" > /tmp/test.txt
  # Output: /bin/sh: can't create /tmp/test.txt: Read-only file system
  exit
  ```

### 3. Configure CPU Limits
* **Unbounded CPU stress test:**
  ```bash
  top -bn1 | grep "Cpu(s)" | awk '{print "CPU Usage: " $2 + $4 "%"}'
  docker run --name cpu-container -d busybox:1.37 sh -c "while true; do :; done"
  top -bn1 | grep "Cpu(s)" | awk '{print "CPU Usage: " $2 + $4 "%"}'
  docker rm -f cpu-container
  ```
* **Capped at 50% of 1 CPU core (`--cpus="0.5"`):**
  ```bash
  docker run --name cpu-container --cpus="0.5" -d busybox:1.37 sh -c "while true; do :; done"
  top -bn1 | grep "Cpu(s)" | awk '{print "CPU Usage: " $2 + $4 "%"}'
  docker rm -f cpu-container
  ```

### 4. Enforce Non-Root User Execution
* **Default (`root` inside container can modify `/etc/passwd`):**
  ```bash
  docker run -it --rm busybox:1.37 /bin/sh
  id
  echo "test" >> /etc/passwd
  exit
  ```
* **Hardened (`--user 1001:1001` blocks system file modification):**
  ```bash
  id
  docker run -it --rm --user 1001:1001 busybox:1.37 /bin/sh
  id
  echo "test" >> /etc/passwd
  # Output: /bin/sh: can't create /etc/passwd: Permission denied
  exit
  ```

---

## Objective 3: Manage Sensitive Data
**Goal:** Progress from hardcoded credentials to environment variables, and finally to centralized secrets management with HashiCorp Vault.

### 1. Baseline: Hardcoded Secrets (`db-app:0.0.1`)
```bash
cd ~/challenges/04
cat app.py
cat Dockerfile

docker build -t db-app:0.0.1 .
docker run --name db-app -d db-app:0.0.1
docker logs db-app
docker rm -f db-app
```

### 2. Environment Variables (`db-app:0.0.2`)
Updated `app.py` to read `os.environ.get("DB_USER")` and `os.environ.get("DB_PASS")`:
```bash
docker build -t db-app:0.0.2 .
docker run --name db-app-env -e DB_USER="ps-user" -e DB_PASS="environment-pass" -d db-app:0.0.2
docker logs db-app-env
docker exec -it db-app-env printenv
```

### 3. Dynamic Secret Injection with HashiCorp Vault (`db-app:0.0.3`)
1. **Start Vault Dev Server & Store Secret:**
   ```bash
   vault server -dev &
   export VAULT_ADDR="http://127.0.0.1:8200"
   export VAULT_TOKEN="<ROOT_TOKEN>"
   vault kv put secret/database username="ps-user" password="vault-pass"
   ```
2. **Create Read-Only Policy & App Token:**
   ```bash
   cat vault-db-app-policy.hcl
   vault policy write db-app-policy vault-db-app-policy.hcl
   vault policy list
   vault token create -policy=db-app-policy

   sudo mkdir -p /vault/tokens
   sudo chown pslearner:pslearner /vault/tokens
   echo "<APP_TOKEN>" > /vault/tokens/db-app
   ```
3. **Updated `Dockerfile`:**
   ```dockerfile
   FROM python:3.9-slim-buster
   WORKDIR /app
   COPY vault /usr/local/bin/
   RUN mkdir -p /vault/secrets
   COPY vault-agent-config.hcl /vault/config.hcl
   COPY app.py .
   ENTRYPOINT ["/bin/sh", "-c", "vault agent -config /vault/config.hcl & sleep 5 && python app.py"]
   ```
4. **Updated `app.py`:**
   ```python
   import os
   import time

   def connect_to_database():
       with open("/app/secrets/db_user") as f:
           username = f.read().strip()
       with open("/app/secrets/db_pass") as f:
           password = f.read().strip()
       print(f"Connecting to database with user: {username}", flush=True)
       print(f"Connecting to database with password: {password}", flush=True)
       time.sleep(3600)

   if __name__ == "__main__":
       connect_to_database()
   ```
5. **Build, Run & Clean Up:**
   ```bash
   docker build -t db-app:0.0.3 .
   docker run --name db-app-vault -v /vault/tokens/db-app:/vault/secrets/token --network "host" -d db-app:0.0.3
   docker logs db-app-vault
   docker rm -f db-app-vault
   ```

---

## Objective 4: Monitor Suspicious Activity (Wazuh & Falco)
**Goal:** Forward Falco runtime security events to Wazuh SIEM, detect interactive shells and sensitive file tampering, and remediate compromised containers.

### 1. Wazuh Configuration Reference
* **Verify service & access dashboard (`https://localhost` | `admin` / `PS-admin1`):**
  ```bash
  sudo systemctl status wazuh-manager
  grep sudoers.d /var/log/falco.log | head -1
  ```
* **Ingest Falco JSON logs (`/var/ossec/etc/ossec.conf`):**
  ```xml
  <ossec_config>
    <localfile>
      <log_format>json</log_format>
      <location>/var/log/falco.log</location>
    </localfile>
  </ossec_config>
  ```
* **Custom Detection Rules (`/var/ossec/etc/rules/local_rules.xml`):**
  ```xml
  <group name="falco">
    <rule id="100002" level="10">
      <decoded_as>json</decoded_as>
      <field name="rule">Terminal shell in container</field>
      <description>Falco detected a shell spwaned in a container.</description>
    </rule>
    <rule id="100003" level="10">
      <decoded_as>json</decoded_as>
      <field name="rule">Create Hardlink Over Sensitive Files</field>
      <description>Falco detected a change in a sensitive file.</description>
    </rule>
  </group>
  ```
* **Restart Wazuh Manager:**
  ```bash
  sudo systemctl restart wazuh-manager
  sudo systemctl status wazuh-manager
  ```
  *(Note: In this lab session, `/var/ossec` was not provisioned by the sandbox image, though the attack simulation and container containment steps below were executed).*

### 2. Attack Simulation & Container Remediation
```bash
# Spawn target container
docker run --name challenge5-container -d busybox:1.37 sleep infinity

# Simulate unauthorized shell access & credential enumeration
docker exec -it challenge5-container sh
cat /etc/passwd
exit

# Simulate sensitive file modification (/etc/shadow via passwd)
docker exec -it challenge5-container passwd
# Enter PS-admin1 twice when prompted

# Remediate by terminating and removing the compromised container
docker rm -f challenge5-container
```

---

## Objective 5: Final Vulnerability Audit
**Goal:** Scan the legacy Python base image used in Objective 3 to identify unpatched OS and package vulnerabilities:
```bash
trivy image --scanners vuln python:3.9-slim-buster
```
