# Kubernetes and Docker

<sub>[Back to Kubernetes](../Readme.md#content)</sub>

**Docker builds and runs containers on one machine. Kubernetes decides where containers run across many machines and keeps them running.** They are not rivals: a typical team builds images with Docker and runs them on Kubernetes. If *image* and *container* are new words, read [Container fundamentals](../Container%20fundamentals/Readme.md) first.

In Java terms, Docker is like Maven packaging your app into a runnable JAR, and Kubernetes is the operations team that decides which servers run it and restarts it when it crashes.

## What Docker does

- `docker build` turns a `Dockerfile` and your source files into an **image**.
- `docker run` starts a **container** from that image on your machine.
- `docker push` uploads the image to a **registry** so other machines can download it.
- **Docker Compose** starts several containers together, for example app, database and cache, for local development.

![dockerfile-compose.svg](images/dockerfile-compose.svg)

## Where each one sits in the cluster

Follow the image from left to right in the picture. Docker works **outside the cluster**, on your laptop or in a CI pipeline: it builds `checkout:2.0` and pushes it to a registry.

Inside the cluster, the **control plane** decides which node runs each Pod. On every worker node, the **kubelet** asks the **container runtime**, here **containerd**, to start the containers. It does this through the **Container Runtime Interface (CRI)**, a standard API. containerd pulls `checkout:2.0` from the registry and runs it. Docker Engine is not installed on the nodes.

![docker-kubernetes-runtime.svg](images/docker-kubernetes-runtime.svg)

## The everyday workflow

1. Build the image: `docker build -t registry.example.com/checkout:2.0 .`
2. Push it: `docker push registry.example.com/checkout:2.0`
3. Write a [Deployment](../Deployments/Readme.md) that names this image and the number of copies.
4. Apply it: `kubectl apply -f deployment.yaml`. Kubernetes places the Pods, and each node's runtime starts them.

### Common surprises

- **"Kubernetes dropped Docker."** Kubernetes 1.24 removed **dockershim**, its built-in adapter for Docker Engine. Nodes now use containerd or CRI-O directly. Your Docker-built images still run unchanged, because they follow the shared OCI image format.
- **Docker uses containerd too.** Docker Engine runs containers through containerd underneath, which is why a node can use containerd without Docker.
- **Compose is not Kubernetes.** A `compose.yaml` file does not deploy to a cluster. Kubernetes needs its own YAML, such as a Deployment and a Service.

# Sources

- [Docker — Platform, Engine, images, containers, and registries](https://docs.docker.com/get-started/docker-overview/)
- [Docker — Compose application model](https://docs.docker.com/compose/intro/compose-application-model/)
- [Docker — containerd in Docker Engine](https://docs.docker.com/engine/storage/containerd/)
- [Docker — Build and publish an image](https://docs.docker.com/get-started/docker-concepts/building-images/build-tag-and-publish-an-image/)
- [Kubernetes — Deployments and Pod templates](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Kubernetes — Container Runtime Interface](https://kubernetes.io/docs/concepts/containers/cri/)
- [Kubernetes — Node runtimes and Docker Engine adapters](https://kubernetes.io/docs/setup/production-environment/container-runtimes/)
- [Kubernetes — Dockershim removal and image compatibility](https://kubernetes.io/blog/2022/02/17/dockershim-faq/)
