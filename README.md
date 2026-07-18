# Day 1: Creating a Kubernetes Cluster and Pod

This guide explains how to create a local Kubernetes cluster with [Kind](https://kind.sigs.k8s.io/) and deploy the Pod defined in this directory.

## Prerequisites

Install the following tools before you begin:

- [Docker](https://docs.docker.com/get-docker/)
- [Kind](https://kind.sigs.k8s.io/docs/user/quick-start/#installation)
- [kubectl](https://kubernetes.io/docs/tasks/tools/)

Confirm that they are available:

```bash
docker --version
kind version
kubectl version --client
```

Make sure Docker is running before creating the cluster.

## 1. Create the cluster

From the repository root, run:

```bash
kind create cluster --name day1 --config day1/kind/kind-cluster.yaml
```

The configuration creates a cluster with three nodes:

- One control-plane node
- Two worker nodes

Kind automatically updates your kubeconfig so that `kubectl` can connect to the new cluster.

Check the cluster and wait until all nodes show the `Ready` status:

```bash
kubectl cluster-info --context kind-day1
kubectl get nodes
```

## 2. Create the Pod

Apply the Pod manifest:

```bash
kubectl apply -f day1/kind/pod.yaml
```

This creates a Pod named `corinthians-2` with one NGINX container listening on port 80.

Check its status:

```bash
kubectl get pods
kubectl describe pod corinthians-2
```

Wait until the Pod shows the `Running` status before continuing.

## 3. Access NGINX

Forward a local port to the Pod:

```bash
kubectl port-forward pod/corinthians-2 8080:80
```

Keep this command running and open <http://localhost:8080> in a browser. You can also test it from another terminal:

```bash
curl http://localhost:8080
```

Press `Ctrl+C` to stop port forwarding.

## 4. Clean up

Delete only the Pod:

```bash
kubectl delete -f day1/kind/pod.yaml
```

Delete the entire cluster when you finish:

```bash
kind delete cluster --name day1
```

