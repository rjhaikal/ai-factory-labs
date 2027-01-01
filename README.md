# ai-factory-labs

Exercises for a GPU platform on Kubernetes: the manifests and configuration files used in each lesson, one folder per lesson.

The platform these exercises run on is a separate repository, [ai-factory-gitops](https://github.com/rjhaikal/ai-factory-gitops): Argo CD installs it, and it holds no exercises. Nothing in this repository is synced by Argo CD. You apply the files by hand, break things on purpose, and delete them again.

## Lessons

| Folder | Lesson | Runs on |
|---|---|---|
| [`01-gpu-scheduling/`](01-gpu-scheduling/) | Kubernetes GPU scheduling: fit, Pending reasons, queue pressure | Simulated GPU nodes |
| [`02-kai-scheduler/`](02-kai-scheduler/) | Queues with KAI Scheduler: quota, borrowing, reclaim, gang scheduling | Simulated GPU nodes |
| [`03-gpu-sharing/`](03-gpu-sharing/) | Ways to share a GPU: whole GPUs, time-slicing, why MPS and MIG need more, vGPU | One real worker with a mock NVML library, and one simulated node |

More folders arrive as the lessons are done.

## Where each file comes from

Every lesson README has a table with one of these labels per file:

| Label | Meaning |
|---|---|
| **course** | Copied unchanged from [AI Factory Operations Lab](https://github.com/ld-singh/ai-factory-ops-lab) at commit `bfff8cd` |
| **changed** | A course file with changes, for example for newer software versions. The lesson README says what changed and why |
| **new** | Written for this repository |

## Licence

- Files labelled **course** or **changed** come from AI Factory Operations Lab, Copyright (c) 2026 Lovedeep Singh, under the MIT licence: see [`LICENSE-course`](LICENSE-course).
- Everything else is under the MIT licence in [`LICENSE`](LICENSE).

## Use

```bash
git clone https://github.com/rjhaikal/ai-factory-labs.git
cd ai-factory-labs/01-gpu-scheduling
```

You need a cluster with simulated or real GPU nodes, for example one built from ai-factory-gitops.
