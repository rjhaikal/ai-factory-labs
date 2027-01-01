# 01b - Queue-based GPU scheduling with KAI Scheduler

The default scheduler hands out GPUs first come, first served. KAI Scheduler adds queues: each team gets a guaranteed quota, may borrow idle GPUs beyond it, gives them back when the owner returns, and can ask for a group of pods that starts all together or not at all.

Needs KAI Scheduler and its queues from [ai-factory-gitops](https://github.com/rjhaikal/ai-factory-gitops) (`team-research` and `team-prod` with quota 8, limit 16; `gang-demo` with the whole fleet), on a 32-GPU fleet.

## Files

| File | Source | What it does |
|---|---|---|
| `namespace.yaml` | course | Namespace `kai-demo` |
| `exercise-a-quota.yaml` | course | Two teams, 8 GPU pods each: both get their full quota |
| `exercise-b-borrow.yaml` | course | team-prod asks for 16, double its quota, while team-research is idle |
| `b2-borrow-train.yaml` | changed | Exercise B with `priorityClassName: train`, so the pods may borrow |
| `exercise-c-reclaim.yaml` | course | team-research comes back and asks for its 8 |
| `lab-queues.yaml` | new | Three queues for the reclaim exercise, outside the platform. Delete them afterwards |
| `c2-prod-32.yaml` | changed | 32 borrowing pods in `lab-prod`: the whole fleet |
| `c2-research-16.yaml` | changed | 16 pods for `lab-research`: KAI must evict borrowed pods |
| `exercise-d-filler.yaml` | course | 24 pods that leave only 8 GPUs free |
| `exercise-d-gang.yaml` | course | A gang of 10 with the size annotation in the pod template: ignored since KAI v0.18 |
| `gang-job-fixed.yaml` | changed | The same gang, with the annotation on the Deployment |
| `pod-missing-scheduler.yaml` | new | A pod with a queue label but no `schedulerName`: the default scheduler takes it |

See what a changed file changes:

```bash
diff exercise-b-borrow.yaml b2-borrow-train.yaml
diff exercise-c-reclaim.yaml c2-research-16.yaml
diff exercise-d-gang.yaml gang-job-fixed.yaml
```

## The two rules every pod needs

```yaml
metadata:
  labels:
    kai.scheduler/queue: team-prod   # which queue pays for the GPUs
spec:
  schedulerName: kai-scheduler       # without it, the default scheduler ignores the queue
```

## Clean up

```bash
kubectl delete namespace kai-demo
kubectl delete -f lab-queues.yaml --ignore-not-found
```

## Limits

On simulated nodes nothing runs, so this shows KAI's decisions (who gets a GPU, who is evicted), not the effect on real jobs. The queues of the platform are in Git: change them by pull request, because Argo CD reverts manual changes.
