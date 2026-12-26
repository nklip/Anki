# Jobs

<sub>[Back to Kubernetes](../Readme.md#content)</sub>

**The Job resource (`batch/v1`) became generally available in Kubernetes v1.2.**

A **Job** defines a task that should finish, such as generating a report. **The Job belongs to a [namespace](../Namespaces/Readme.md). Its [Pods](../Pods/Readme.md) run the code on worker nodes.** Once the required number of Pods succeed, Kubernetes marks the Job `Complete` and stops creating Pods for it.

## Where the Job lives in the cluster

1. You submit the Job through the Kubernetes application programming interface (API). The **API server** stores the Job as a record in **etcd**, the cluster's database.
2. In the [control plane](../Cluster%20components/Readme.md), the **Job controller** reads the Job's specification (`spec`). It creates Pods from `spec.template` in the Job's namespace and records progress in `status`.
3. The **scheduler** assigns each new Pod to a node. The **kubelet**, an agent on that node, asks the container runtime to start the Pod's containers.

Follow the two attempts from left to right. Suppose the first Pod fails on node A. The controller creates a **new Pod** for the same `greeting` Job. The scheduler can choose the same node or a different one. Here the retry succeeds on node B.

![job-completion.svg](images/job-completion.svg)

## One successful Pod is enough

The container prints a greeting and exits. The command normally succeeds on the first try.

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: greeting
  namespace: default
spec:
  completions: 1
  parallelism: 1
  backoffLimit: 2
  activeDeadlineSeconds: 120
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: greeting
          image: busybox:1.36
          command: ["echo", "Hello from a Job"]
```

- `completions: 1` sets the success target. `parallelism: 1` asks for one active Pod at a time.
- `restartPolicy: Never` prevents the kubelet from restarting a failed container in that Pod. With `OnFailure`, the kubelet can retry the container in place.
- `backoffLimit: 2` allows up to two retries. `activeDeadlineSeconds: 120` gives the Job two minutes for **all attempts together**. The Job fails if it runs out of retries or time before it succeeds.

## Which node ran the task?

The Job itself has no node assignment. After creating it, check `COMPLETIONS` on the Job and `NODE` on each of its Pods.

```bash
kubectl get job greeting -n default
kubectl get pods -n default -l batch.kubernetes.io/job-name=greeting -o wide
```

**`1/1` means one success.** The program may have started more than once. Make the work **idempotent** so repeating it has the same effect. For example, a retry can overwrite `report-2026-06-05.csv` without creating a duplicate report.

For a fresh Job every morning, use a [CronJob](../CronJobs/Readme.md).

# Sources

- [Kubernetes v1.2 release notes — Job availability](https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG/CHANGELOG-1.2.md#other-notable-improvements)
- Kubernetes — [Jobs](https://kubernetes.io/docs/concepts/workloads/controllers/job/) and [Job API fields](https://kubernetes.io/docs/reference/kubernetes-api/batch/job-v1/)
- Kubernetes — [Cluster architecture](https://kubernetes.io/docs/concepts/architecture/) and [how the Job controller uses the API server](https://kubernetes.io/docs/concepts/architecture/controller/#control-via-api-server)
- Kubernetes — [Owners and dependents](https://kubernetes.io/docs/concepts/overview/working-with-objects/owners-dependents/) and [Pod lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)
- Kubernetes — [kubectl output formats](https://kubernetes.io/docs/reference/kubectl/quick-reference/#formatting-output) and [watching a scheduled Job complete](https://kubernetes.io/docs/tasks/job/automated-tasks-with-cron-jobs/#creating-a-cronjob)
