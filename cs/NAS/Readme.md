# NAS

<sub>[Back to Computer Science](../Readme.md#content)</sub>

**NAS (network-attached storage)** is a dedicated storage box on the ordinary network that shares **files**. It runs its own small operating system and its own file system. Servers and laptops ask it for files by name over a file-sharing protocol, usually **NFS** on Linux and **SMB** on Windows, and many machines can use the same files at once.

Compare it with its siblings: [DAS](../DAS/Readme.md) is a disk that belongs to one server, and a [SAN](../SAN/Readme.md) shares raw disk blocks instead of files.

## How it works

The same online shop stores invoice PDFs. Two web servers, `app-1` and `app-2`, both mount the NAS share `files.example.com:/invoices` at the local path `/mnt/invoices`. Mounting attaches the remote folder to the local directory tree.

1. `app-1` saves an invoice with ordinary Java file I/O:

   ```java
   Files.write(Path.of("/mnt/invoices/inv-42.pdf"), pdfBytes);
   ```

2. The operating system's NFS client turns that into file requests, such as "create `inv-42.pdf`" and "write these bytes", and sends them across the LAN.
3. The NAS finds the file by name, and **its own** file system decides which disk blocks hold it. `app-1` never sees those blocks.
4. Later a customer's request lands on `app-2`. It opens the same path and gets the same file.

In the diagram, both servers send file requests across the LAN to one NAS. Notice where the file system box sits: inside the NAS, not on the servers. That is the key difference from DAS and SAN.

![nas-shared-files.svg](images/nas-shared-files.svg)

A Java analogy: a NAS is like a shared service with `put(name, bytes)` and `get(name)`. Callers say *what* they want; the service decides *how* it is stored.

## Where it is used

- Shared team folders, home directories, uploads, and media served by several web servers.
- Kubernetes volumes that several Pods mount at once.
- **Cloud example.** Amazon **EFS** is a managed shared file system that servers mount over NFSv4. The [NFS](../Protocols.%20NFS/Readme.md) card covers the protocol itself.

## Important limits

- **The network is in every read and write.** Latency is higher than a local disk, and a network or NAS outage makes file calls hang or fail.
- **Sharing does not coordinate writers.** If two servers rewrite the same file, the NAS does not merge their changes. Use file locks or give each writer its own file. Clients also cache, so a change may not show up on another server instantly.

# Sources

- [IBM — What is network attached storage (NAS)? File access, NFS and SMB, and DAS/SAN comparison](https://www.ibm.com/think/topics/network-attached-storage)
- [AWS — The difference between block, file, and object storage](https://aws.amazon.com/compare/the-difference-between-block-file-object-storage/)
- [Microsoft — SMB overview for file servers](https://learn.microsoft.com/windows-server/storage/file-server/file-server-smb-overview)
- [Linux NFS manual — Mounts, cache consistency, and failure behavior](https://man7.org/linux/man-pages/man5/nfs.5.html)
- [Kubernetes — NFS volumes shared between Pods](https://kubernetes.io/docs/concepts/storage/volumes/#nfs)
- [Amazon EFS — What is Amazon EFS? (NFSv4.0 and 4.1)](https://docs.aws.amazon.com/efs/latest/ug/whatisefs.html)
