# 03 - Ways to share a GPU

One GPU can be shared in four ways: **time-slicing** and **MPS** (software), **MIG** (hardware) and **vGPU** (hypervisor). This lesson sets them up for real where a lab without GPUs allows it:

- **Time-slicing runs for real**: the real NVIDIA device plugin, on a worker where a mock NVML library pretends to be 8 A100 GPUs.
- **MPS and MIG do not run** on the mock library. The lesson shows why.
- **MIG scheduling is imitated** by a simulated node that only advertises MIG resource names.

The course this repository follows only compares the four ways in a table. This lesson is new.

Needs the GPU sharing patch from [ai-factory-gitops](https://github.com/rjhaikal/ai-factory-gitops) (section "GPU sharing on a real worker"): the real GPU Operator, the pool `mock-a100`, the pool `mig-imitation`, and the ConfigMap `gpu-sharing-config`. It also needs the namespace `gpu-share`.

## Files

| File | Source | What it does |
|---|---|---|
| `share-demo.yaml` | new | Pods that ask for `nvidia.com/gpu: 1` on the mock worker: whole GPUs, then time-sliced replicas |
| `kwok-gpu-mig-0.yaml` | new | A simulated node in the pool `mig-imitation`: 7 x `mig-1g.10gb` and 2 x `mig-3g.40gb`, names only |
| `mig-demo.yaml` | new | 8 pods that each ask for one `mig-1g.10gb` slice. Only 7 exist |
| `ask-two.yaml` | new | A pod that asks for 2 time-sliced GPUs, refused by the config `ts-4-strict` |

Pick a sharing config with a node label. The keys are in the ConfigMap `gpu-sharing-config`:

```bash
kubectl label node <worker> nvidia.com/device-plugin.config=ts-4 --overwrite
```

## Things the first run found

- **Delete the placeholder Deployment after enabling the GPU Operator.** Without the operator, the fake-gpu-operator chart creates a Deployment `gpu-operator` with 0 replicas and a different selector. A selector cannot change, so Argo CD shows `ComparisonError ... spec.selector ... field is immutable`. Run `kubectl -n gpu-operator delete deployment gpu-operator` once. The same happens in reverse when you turn the operator off.
- **The GPU Operator needs two NFD labels on the GPU node**, to pick images for the node's OS. With NFD off, it stops with `unable to retrieve OS name from label feature.node.kubernetes.io/system-os_release.ID`. Write them by hand, with the values of the node's OS:

  ```bash
  kubectl label node <worker> \
    feature.node.kubernetes.io/system-os_release.ID=ubuntu \
    feature.node.kubernetes.io/system-os_release.VERSION_ID=24.04
  ```

- **Clean the worker's disk afterwards.** The container toolkit leaves `/usr/local/nvidia/toolkit`, and k3s finds it there and adds NVIDIA runtimes to its containerd config on the next start. Delete the folder, then restart the k3s agent.
