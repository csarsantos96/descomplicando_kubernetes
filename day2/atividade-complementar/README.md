# Kubernetes Day 2 — `emptyDir` Volume Activity

This activity demonstrates how to create a Kubernetes Pod with:

- An Ubuntu container
- An `emptyDir` volume mounted at `/dados`
- CPU and memory requests
- CPU and memory limits
- A `sleep` command to keep the container running

## Objective

Create a Pod named `atividade`, mount a temporary volume inside the container, define resource requests and limits, deploy the Pod, and verify the resulting configuration.

## Project Structure

```text
day2/
└── atividade-complementar/
    ├── pod.yaml
    └── README.md
```

## 1. Create the Activity Directory

```bash
mkdir atividade-complementar
cd atividade-complementar
```

## 2. Generate the Initial Pod Manifest

The following command generates a basic Pod manifest without creating the resource in the cluster:

```bash
kubectl run atividade   --image=ubuntu   --dry-run=client   -o yaml > pod.yaml
```

Explanation:

- `kubectl run atividade` defines the Pod name.
- `--image=ubuntu` uses the Ubuntu container image.
- `--dry-run=client` generates the resource locally without sending it to the Kubernetes API.
- `-o yaml` prints the resource in YAML format.
- `> pod.yaml` redirects the generated YAML to a file.

## 3. Edit the Manifest

Open the generated file:

```bash
vim pod.yaml
```

Use the following configuration:

```yaml
apiVersion: v1
kind: Pod
metadata:
  labels:
    run: atividade
  name: atividade
spec:
  containers:
    - image: ubuntu
      name: atividade

      args:
        - sleep
        - "3600"

      volumeMounts:
        - name: dados-temporarios
          mountPath: /dados

      resources:
        requests:
          cpu: "0.5"
          memory: "200Mi"
        limits:
          cpu: "1.5"
          memory: "256Mi"

  dnsPolicy: ClusterFirst
  restartPolicy: Always

  volumes:
    - name: dados-temporarios
      emptyDir: {}
```

## 4. Manifest Explanation

### Container Command

```yaml
args:
  - sleep
  - "3600"
```

The Ubuntu container runs `sleep 3600`, keeping it active for 3,600 seconds.

### Volume Mount

```yaml
volumeMounts:
  - name: dados-temporarios
    mountPath: /dados
```

This configuration mounts the volume named `dados-temporarios` at `/dados` inside the container.

The name used in `volumeMounts` must exactly match the name declared under `volumes`.

### `emptyDir` Volume

```yaml
volumes:
  - name: dados-temporarios
    emptyDir: {}
```

An `emptyDir` volume is created when the Pod is assigned to a node. It initially starts empty and exists for the lifetime of the Pod.

The data survives a container restart inside the same Pod. However, the data is deleted when the Pod is removed.

Because no `sizeLimit` was configured, Kubernetes displays:

```text
SizeLimit: <unset>
```

### Resource Requests

```yaml
requests:
  cpu: "0.5"
  memory: "200Mi"
```

The scheduler uses these values when deciding which node has enough capacity to run the Pod.

- `cpu: "0.5"` is equivalent to `500m`, or half of one CPU core.
- `memory: "200Mi"` requests 200 mebibytes of memory.

### Resource Limits

```yaml
limits:
  cpu: "1.5"
  memory: "256Mi"
```

These values define the maximum resources available to the container.

- `cpu: "1.5"` is displayed by Kubernetes as `1500m`.
- `memory: "256Mi"` limits the container to 256 mebibytes of memory.

The requests must not be greater than their corresponding limits.

## 5. Create the Pod

Apply the manifest:

```bash
kubectl apply -f pod.yaml
```

Expected output:

```text
pod/atividade created
```

## 6. Verify the Pod

List the Pods with additional information:

```bash
kubectl get pods -o wide
```

Example result:

```text
NAME        READY   STATUS    RESTARTS   AGE   IP           NODE
atividade   1/1     Running   0          28s   10.244.2.3   giropops-worker
```

The important fields are:

- `READY 1/1`: the container is ready.
- `STATUS Running`: the Pod is running normally.
- `RESTARTS 0`: the container has not restarted.
- `NODE giropops-worker`: the Pod was scheduled on this worker node.

## 7. Inspect the Pod

Use `kubectl describe` to inspect the complete Pod configuration:

```bash
kubectl describe pod atividade
```

The output confirms the container arguments:

```text
Args:
  sleep
  3600
```

It also confirms the configured resources:

```text
Limits:
  cpu:     1500m
  memory:  256Mi

Requests:
  cpu:     500m
  memory:  200Mi
```

The mounted directory is shown under `Mounts`:

```text
/dados from dados-temporarios (rw)
```

The volume is shown under `Volumes`:

```text
dados-temporarios:
  Type:       EmptyDir
  Medium:
  SizeLimit:  <unset>
```

The Pod received the `Burstable` QoS class because resource requests and limits were configured, but the request values are not equal to the limit values:

```text
QoS Class: Burstable
```

The events at the end of the output confirm that Kubernetes successfully:

1. Scheduled the Pod.
2. Pulled the Ubuntu image.
3. Created the container.
4. Started the container.

## 8. Test the Mounted Volume

Open a shell inside the running container:

```bash
kubectl exec -it atividade -- bash
```

Check the mounted directory:

```bash
ls -ld /dados
```

Create a test file:

```bash
echo "Temporary Kubernetes data" > /dados/teste.txt
```

Read the file:

```bash
cat /dados/teste.txt
```

Expected output:

```text
Temporary Kubernetes data
```

Exit the container:

```bash
exit
```

## 9. Test Data Persistence After a Container Restart

Get the container ID:

```bash
kubectl get pod atividade   -o jsonpath='{.status.containerStatuses[0].containerID}'
```

A simpler and safer way to observe the volume behavior during this activity is to wait for the `sleep 3600` process to finish. Because the Pod uses `restartPolicy: Always`, Kubernetes restarts the container while keeping the same Pod and its `emptyDir` volume.

After the restart, connect again:

```bash
kubectl exec -it atividade -- bash
```

Check the file:

```bash
cat /dados/teste.txt
```

The file should still exist because the Pod was not deleted.

## 10. Delete the Pod

Delete the resource:

```bash
kubectl delete -f pod.yaml
```

Expected output:

```text
pod "atividade" deleted
```

When the Pod is deleted, the `emptyDir` volume and the data stored in `/dados` are also removed.

## What Was Learned

In this activity, we learned how to:

- Generate a Pod manifest using `kubectl run`.
- Edit and apply a Kubernetes YAML manifest.
- Configure CPU and memory requests.
- Configure CPU and memory limits.
- Create and mount an `emptyDir` volume.
- Inspect a Pod using `kubectl describe`.
- Verify the container arguments, resources, volume mount, QoS class, and events.
- Understand the lifecycle of temporary Pod storage.

## References

- [Kubernetes Documentation — Volumes](https://kubernetes.io/docs/concepts/storage/volumes/)
- [Kubernetes Documentation — Ephemeral Volumes](https://kubernetes.io/docs/concepts/storage/ephemeral-volumes/)
- [Kubernetes Documentation — Resource Management for Pods and Containers](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
- [Kubernetes Documentation — kubectl run](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_run/)
- [Kubernetes Documentation — kubectl apply](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_apply/) 
- [DescomplicandoKubernete - Descomplicando Kubernets](https://github.com/badtuxx/CertifiedContainersExpert/tree/main/DescomplicandoKubernetes)
