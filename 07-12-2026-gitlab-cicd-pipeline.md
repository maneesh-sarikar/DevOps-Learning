# DevOps Continuous Integration and Delivery: Setting Up a CI/CD Pipeline

**Date:** December 7, 2026  
**Status:** ✅ Completed  

## Overview
This lab covers verifying a self-hosted GitLab environment, configuring SSH authentication, registering a Docker-based `gitlab-runner`, and building multi-stage (`build`, `test`, `deploy`) CI/CD pipelines using `.gitlab-ci.yml`.

---

## Objectives & Commands

### Objective 1: Verify the Lab Environment
Monitored the `gitlab-ce` installation and service startup, verified Docker, Terraform, and `gitlab-runner` versions/status, validated hostname and `/etc/hosts` mappings, and reconfigured GitLab.

```bash
watch "ps -ef | grep gitlab-ce"
watch "sudo gitlab-ctl status"
sudo docker version
terraform version
sudo gitlab-runner status
hostname
cat /etc/hosts
sudo gitlab-ctl reconfigure
```

### Objective 2: Set up and Configure GitLab
Retrieved the initial root password, generated and registered an SSH key in GitLab (`http://example.com`), cloned the `ci-cd` project repository, configured Git global user settings, and registered/configured a Docker `gitlab-runner` (`self-hosted` using `alpine:latest`).

```bash
sudo cat /etc/gitlab/initial_root_password
ssh-keygen
cd /home/pslearner/.ssh/
cat id_rsa.pub

cd ~
git clone <SSH_CLONE_URL>
git config --global user.name "PS Learner"
git config --global user.email "pslearner@example.com"

# Register runner using command copied from GitLab UI
sudo gitlab-runner register ...

# Configure extra_hosts and pull_policy = "never"
sudo vim /etc/gitlab-runner/config.toml
sudo systemctl restart gitlab-runner
sudo systemctl status gitlab-runner
```

### Objective 3: Implement a Unit Testing Stage
Copied lab application files into the `ci-cd` repository, configured `.gitlab-ci.yml` from `gitlab-ci-test.yml`, and pushed changes to trigger the `build` and `test` pipeline stages.

```bash
cd /home/pslearner/lab/
cp -rv * /home/pslearner/ci-cd/
ls -a /home/pslearner/ci-cd/

cd /home/pslearner/ci-cd/ci_files
cp gitlab-ci-test.yml ../.gitlab-ci.yml
cd ..
cat .gitlab-ci.yml

git add -A
git commit -m "First commit"
git push
```

### Objective 4: Implement a Deploy Stage
Updated `.gitlab-ci.yml` using `gitlab-ci-deploy.yml` to add a `deploy` stage (configuring `index.conf` and restarting Apache) and pushed changes to verify all three pipeline jobs (`build`, `test`, `deploy`).

```bash
cp ci_files/gitlab-ci-deploy.yml .gitlab-ci.yml
cat .gitlab-ci.yml

git add -A
git commit -m "Deploy Stage"
git push
```
