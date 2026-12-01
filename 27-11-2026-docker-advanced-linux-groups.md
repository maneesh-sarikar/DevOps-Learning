# DevOps Learning Log – 27-11-2026

## Topics Covered
* **Dockerfile Fundamentals**: Writing instructions (`FROM`, `RUN`, `COPY`, `ADD`, `WORKDIR`, `EXPOSE`, `ENV`) to automate custom container image builds.
* **Multi-Stage Dockerfiles**: Using multiple `FROM` statements in a single Dockerfile to separate build-time dependencies from the final lightweight runtime image, reducing image size and attack surface.
* **ENTRYPOINT vs. CMD**:
  * `ENTRYPOINT`: Configures the primary executable that always runs when the container starts (not easily overridden by CLI arguments).
  * `CMD`: Provides default arguments to `ENTRYPOINT` or sets a default command that can be easily overridden at runtime via `docker run`.
* **Essential Docker Commands**: Managing the container and image lifecycle (`docker build`, `docker run`, `docker ps`, `docker exec`, `docker logs`, `docker stop`, `docker rm`, `docker rmi`, `docker inspect`).
* **Docker Architecture & File System Flow**:
  * **Architecture**: Client-server model using the Docker CLI (Client), Docker Daemon (`dockerd`), `containerd`, `runc`, and image registries.
  * **File System Flow**: Layered Union File System (OverlayFS) combining read-only image layers with a thin, ephemeral read-write container layer (Copy-on-Write strategy).
* **Linux User & Group Management**: Creating, modifying, and managing user groups and permissions (`groupadd`, `groupmod`, `groupdel`, `usermod -aG`, `groups`, `/etc/group`, and `chgrp`).

---

## Key Takeaways
* Multi-stage builds keep production images clean by discarding compilers, SDKs, and temporary build artifacts.
* Combining `ENTRYPOINT` (executable) and `CMD` (default flags) creates flexible, predictable container entry behaviors.
* Understanding Copy-on-Write (CoW) in Docker's layered file system explains why container data is ephemeral unless persisted via volumes or bind mounts.
