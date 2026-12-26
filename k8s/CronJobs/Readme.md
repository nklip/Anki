# CronJobs

<sub>[Back to Kubernetes](../Readme.md#content)</sub>

**CronJob became stable in Kubernetes v1.21.**

A **CronJob** tells Kubernetes when to create a new [Job](../Jobs/Readme.md) for a recurring task, such as generating a daily report. **The schedule stays in the control plane after the Job's [Pods](../Pods/Readme.md) finish.**

## Where the CronJob lives in the cluster

You submit a CronJob through the Kubernetes application programming interface (API). In the [control plane](../Cluster%20components/Readme.md), the API server stores the CronJob and its Jobs as records in **etcd**, the cluster's database. Only the Pods get assigned to nodes.

1. The **CronJob controller** checks **when** a run is due. It uses `spec.jobTemplate` to create a Job for that run.
2. The **Job controller** creates one or more Pods to do the work. It can retry a failed attempt under the same Job.
3. The **scheduler** decides **where** each Pod runs. The **kubelet** on the chosen node starts the Pod's containers through the container runtime.

Start at `daily-greeting` and follow each day's Job down to its Pod. The CronJob, both Jobs and both Pods share the `default` [namespace](../Namespaces/Readme.md). The scheduler picks different workers here, but it could choose the same node twice.

![cronjob-schedule.svg](images/cronjob-schedule.svg)

## A daily greeting at 02:00

The five schedule fields are minute, hour, day of month, month and day of week. Each `*` matches any value, so `0 2 * * *` means 02:00 every day. The `timeZone` field, stable since Kubernetes v1.27, tells Kubernetes to use Coordinated Universal Time (UTC) in this example.

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: daily-greeting
  namespace: default
spec:
  schedule: "0 2 * * *"
  timeZone: "Etc/UTC"
  concurrencyPolicy: Forbid
  startingDeadlineSeconds: 600
  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: Never
          containers:
            - name: greeting
              image: busybox:1.36
              command: ["echo", "Scheduled greeting"]
```

## What if the previous Job is still running?

`concurrencyPolicy` applies only to Jobs from the same CronJob.

- `Allow` (default) lets Jobs overlap.
- `Forbid` skips the new start while the previous Job is active.
- `Replace` cancels the active Job and starts a new one.

Suppose `Forbid` blocks Tuesday's run at 02:00 because Monday's Job is still active. **`startingDeadlineSeconds: 600` gives Kubernetes ten minutes to create Tuesday's Job.** If Monday's Job finishes at 02:06, Tuesday's Job can still start and run past 02:10. If Monday's Job finishes at 02:11, Kubernetes skips Tuesday's run.

A scheduled run can be missed or duplicated. Make the task **idempotent** so repeating it has the same effect. For example, use the report date as a unique key so a second run updates the same report.

## Find the worker node

```bash
kubectl get cronjobs,jobs,pods -n default -o wide
```

Look for names beginning with `daily-greeting`. Read `LAST SCHEDULE` on the CronJob, `COMPLETIONS` on each Job and `NODE` on each Pod.

# Sources

- [Kubernetes — CronJobs](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/)
- [Kubernetes — CronJob API fields](https://kubernetes.io/docs/reference/kubernetes-api/batch/cron-job-v1/)
- [Kubernetes — Cluster architecture](https://kubernetes.io/docs/concepts/architecture/)
- [Kubernetes — Built-in controllers](https://kubernetes.io/docs/reference/command-line-tools-reference/kube-controller-manager/)
- [Kubernetes — Jobs and retries](https://kubernetes.io/docs/concepts/workloads/controllers/job/)
- [Kubernetes — Owners and dependents](https://kubernetes.io/docs/concepts/overview/working-with-objects/owners-dependents/)
- [Kubernetes — Running automated tasks with a CronJob](https://kubernetes.io/docs/tasks/job/automated-tasks-with-cron-jobs/)
- [Kubernetes — kubectl output formats](https://kubernetes.io/docs/reference/kubectl/quick-reference/#formatting-output)
