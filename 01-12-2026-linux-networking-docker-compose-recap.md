# DevOps Learning Log – 01-12-2026

## Topics Covered
* **Linux Basics & Text Processing (`grep`)**:
  * Navigating the Linux filesystem hierarchy, managing files/directories, and configuring file permissions (`chmod`, `chown`).
  * Searching and filtering logs and configuration files using `grep` flags (`-i` case-insensitive, `-r` recursive, `-v` invert match, `-n` line numbers, `-E` extended regex).
* **Linux Networking**: Inspecting network interfaces, IP routing, active ports, and connectivity using `ip addr`, `ss`/`netstat`, `ping`, `curl`, `dig`, and checking DNS configuration (`/etc/resolv.conf`).
* **Users, Groups & Package Management**:
  * Managing user accounts, secondary groups (`useradd`, `usermod -aG`, `groupadd`), and privilege escalation (`sudo`).
  * Installing, updating, and maintaining system dependencies via `apt` / `yum` / `dnf`.
* **Docker Essentials & Dockerfile**:
  * Managing images, containers, volumes, and networks across the container lifecycle.
  * Writing optimized `Dockerfile` instructions (`FROM`, `WORKDIR`, `COPY`, `RUN`, `ENV`, `EXPOSE`, `ENTRYPOINT`, `CMD`) and multi-stage builds.
* **Docker Compose**:
  * Defining and running multi-container applications using `docker-compose.yml` (`services`, `networks`, `volumes`, `environment`, `depends_on`).
  * Orchestrating local stacks with `docker compose up -d`, `docker compose down`, `docker compose ps`, and `docker compose logs`.

---

## Key Takeaways
* Combining strong Linux fundamentals (`grep`, networking diagnostics, permissions) with Docker streamlines troubleshooting inside and outside containers.
* Docker Compose replaces long, error-prone `docker run` CLI flags with declarative, version-controlled infrastructure-as-code for multi-service stacks.
