# Docker

<sub>[Back to Computer Science](../Readme.md#content)</sub>

**Docker** lets you package an app and its libraries into a read-only **image**. A **container** is an isolated environment that Docker creates from the image to run the app. With the same image, your laptop and a server can run the same code with the same library versions.

## One image, two containers

A café’s website displays the contents of a file called `status.txt`.

1. **Build once.** `docker build` follows instructions in a text file called a `Dockerfile`. The café’s image includes the website and `status.txt` containing `Open`.
2. **Run twice.** Each `docker run` creates and starts a new container from the image. The two containers, A and B, both display `Open`.
3. **Edit the file in A.** Change `Open` to `Closed`. Compare the values each container reads after the edit.

![docker-image-and-containers.svg](images/docker-image-and-containers.svg)

Each container has its own **writable layer** where Docker records local file changes. A reads `Closed` from its layer. B still reads `Open` from the original image.

## What happens to the edit?

- **Restart A.** If you stop A and start it again with `docker start`, it keeps its writable layer and still displays `Closed`.
- **Replace A.** Removing A deletes its writable layer. A new container from the same image displays `Open`.

# Sources

- [Docker Learn — What is a container?](https://docs.docker.com/learn/content/what-is-a-container/)
- [Docker Docs — Dockerfile overview](https://docs.docker.com/build/concepts/dockerfile/)
- [Docker Docs — Creating and starting containers](https://docs.docker.com/reference/cli/docker/container/run/)
- [Docker Docs — Read-only image layers and writable container layers](https://docs.docker.com/engine/storage/drivers/#container-and-layers)
