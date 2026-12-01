# DevOps Learning Log – 30-11-2026

## Topics Covered
* **Linux Package Management**: Installing, updating, searching, and removing software packages and repositories across distributions using package managers (`apt` / `dpkg` for Debian/Ubuntu and `yum` / `dnf` / `rpm` for RHEL/CentOS).
* **Linux User Groups & Docker Permission Management**:
  * Managing non-root access to the Docker daemon (`docker.sock`) by adding users to the `docker` group (`sudo usermod -aG docker $USER`).
  * Refreshing group membership in active sessions (`newgrp docker`) and understanding the security implications of root-equivalent permissions granted by the `docker` group.
* **Remote Docker Management using SSH & Docker Contexts**:
  * Connecting to and managing remote Docker hosts securely over SSH without exposing the TCP port (`2375`/`2376`).
  * Creating, inspecting, and switching between multiple local and remote Docker environments using `docker context` (`docker context create`, `docker context ls`, `docker context use`).

---

## Key Takeaways
* Running Docker without `sudo` improves workflow efficiency, though membership in the `docker` group grants root-level privileges on the host and should be assigned carefully.
* Using `docker context` with SSH provides a secure, zero-configuration way to deploy and manage containers across remote servers from a single local CLI.
