# 01 - GPU scheduling

Four workloads that show how the default Kubernetes scheduler places GPU pods, and the two most common reasons a GPU pod stays Pending.

The scheduler treats `nvidia.com/gpu` as a plain number: a pod fits a node when the node's free GPU count covers the request. It knows nothing else about GPUs.

## Files

| File | Source | What it does | Expected result |
|---|---|---|---|
| `namespace.yaml` | course | Namespace `gpu-demo` | Created |
| `gpu-pod-schedulable.yaml` | course | 1 GPU, on the `a100` pool | Running on an A100 node |
| `gpu-pod-pending-capacity.yaml` | course | 16 GPUs in one pod | Pending: `Insufficient nvidia.com/gpu`, because no node has 16 |
| `gpu-pod-pending-selector.yaml` | course | 1 GPU, on a `b200` pool that does not exist | Pending: `didn't match Pod's node affinity/selector` |
| `gpu-deployment-queue-pressure.yaml` | course | 40 replicas of 1 GPU each | Some Running, the rest Pending: more demand than GPUs |

The pods tolerate the taint `kwok.x-k8s.io/node=fake:NoSchedule` and select nodes by the label `gpu-pool`, as on the simulated nodes of ai-factory-gitops.

## Run

```bash
kubectl apply -f namespace.yaml
kubectl apply -f gpu-pod-schedulable.yaml
kubectl apply -f gpu-pod-pending-capacity.yaml
kubectl apply -f gpu-pod-pending-selector.yaml
kubectl -n gpu-demo get pods -o wide
```

Read why a pod is Pending: the `Events` at the end of

```bash
kubectl -n gpu-demo describe pod cuda-train-16gpu
kubectl -n gpu-demo describe pod cuda-needs-b200
```

Queue pressure:

```bash
kubectl apply -f gpu-deployment-queue-pressure.yaml
kubectl -n gpu-demo get pods -l app=queue-pressure --no-headers | awk '{print $3}' | sort | uniq -c
```

On a fleet with 32 GPUs, with `cuda-batch-small` holding one of them: 31 Running and 9 Pending. The Pending pods wait forever: the default scheduler has no queues, quotas or fair share.

## Clean up

```bash
kubectl delete namespace gpu-demo
```

## Limits

On simulated nodes the containers never start: the scheduling decision is real, `nvidia-smi` and CUDA are not. `kubectl exec` and `kubectl logs` fail on these pods.
