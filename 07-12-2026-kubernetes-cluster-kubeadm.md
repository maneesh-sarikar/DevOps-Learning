# Building a Basic Kubernetes Cluster

**Date:** December 7, 2026  
**Status:** ✅ Completed  

## Overview
This lab covers bootstrapping a Kubernetes control-plane node using `kubeadm`, configuring Flannel pod networking, making the single-node cluster schedulable, deploying and scaling an `nginx:1.31` web application (`globomantics-web`), and exposing it via a `NodePort` service.

---

## Objectives & Commands

### Objective 1: Access the Terminal and Verify the Cluster Prerequisites
Connected via SSH to the control plane node, confirmed automated setup completion (`setup-complete`), and verified `kubeadm`, `kubectl`, and `containerd`.

```bash
ssh cloud_user@<Public IP>
ls setup-complete
kubeadm version
kubectl version --client
systemctl status containerd
```

### Objective 2: Initialize the Kubernetes Cluster with kubeadm
Confirmed swap was disabled, initialized the Kubernetes control plane with `--pod-network-cidr=10.244.0.0/16`, configured `kubectl` credentials, and verified initial `NotReady` node and `Pending` CoreDNS states.

```bash
swapon --show
sudo kubeadm init --pod-network-cidr=10.244.0.0/16

mkdir -p $HOME/.kube && \
sudo cp /etc/kubernetes/admin.conf $HOME/.kube/config && \
sudo chown $(id -u):$(id -g) $HOME/.kube/config

kubectl cluster-info
kubectl get nodes
kubectl get pods -n kube-system
```

### Objective 3: Configure Cluster Networking and Make the Node Schedulable
Applied the Flannel CNI manifest (`kube-flannel.yml`), verified node readiness (`Ready`) and `kube-system` pods, and removed the control-plane taint so application pods can schedule on the single node.

```bash
kubectl apply -f kube-flannel.yml
kubectl get pods -n kube-flannel
kubectl get nodes
kubectl get pods -n kube-system
kubectl describe node controlplane | grep Taints
kubectl taint nodes --all node-role.kubernetes.io/control-plane-
```

### Objective 4: Deploy a Web Server Application to the Cluster
Created the `globomantics-web` deployment using `nginx:1.31`, inspected its generated YAML manifest, and scaled it to 2 replicas.

```bash
kubectl create deployment globomantics-web --image=nginx:1.31
kubectl rollout status deployment/globomantics-web
kubectl get pods -o wide
kubectl get deployment globomantics-web -o yaml
kubectl scale deployment globomantics-web --replicas=2
kubectl get pods
```

### Objective 5: Expose and Verify Access to the Application
Exposed `globomantics-web` as a `NodePort` service on port `80` and verified HTTP access via both `ClusterIP` and `localhost:<NodePort>`.

```bash
kubectl expose deployment globomantics-web --type=NodePort --port=80
kubectl get service globomantics-web
CLUSTER_IP=\$(kubectl get service globomantics-web -o jsonpath='{.spec.clusterIP}')
curl http://\$CLUSTER_IP
curl http://localhost:<node port>
```
