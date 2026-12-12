# DAS

<sub>[Back to Computer Science](../Readme.md#content)</sub>

**DAS (direct-attached storage)** is storage connected straight to one server, with no network in between: an SSD inside the case, or a disk shelf on a cable. Only that server sees the disk. Its operating system puts its own file system on it, and every other machine has to ask that server for the data.

DAS is one of three siblings. [NAS](../NAS/Readme.md) shares finished **files** over the ordinary network, and [SAN](../SAN/Readme.md) shares raw **disk blocks** over a separate storage network.

## How it works

Take an online shop. Its database server `db-1` runs PostgreSQL on an NVMe SSD inside the same box. A **block** is a fixed-size, numbered chunk of a disk, the unit the disk reads and writes.

1. PostgreSQL saves an order by writing to one of its table files.
2. The server's file system (ext4, XFS, NTFS) knows which blocks hold that file, so it sends the disk a command like "write block 81 920".
3. The command travels over a local link such as SATA, SAS, or NVMe. No network is involved.

Read the diagram from the top. The app servers `app-1` and `app-2` send SQL across the office network (LAN) to `db-1`. Everything below that happens inside the dashed border, which is the one server the disk belongs to. The strip at the bottom answers the same three questions as the NAS and SAN diagrams.

![das-one-server.svg](images/das-one-server.svg)

A Java analogy: DAS is like a `private` field. Only the owning object touches it directly; everyone else calls that object's methods, here by sending SQL to `db-1`.

## Why use it

- **Fast and simple.** There is no network hop, no storage switch, and no extra box to manage.
- **Cheap.** You buy disks, not a storage system.
- **Cloud example.** An Amazon EC2 **instance store** is DAS: disks physically attached to the host computer, meant for temporary data such as caches, buffers, and scratch files.

## Important limits

- **No sharing.** A second server cannot mount the disk. It has to ask `db-1`, so `db-1`'s software becomes the only door to the data.
- **The server is a single point of failure.** If `db-1` dies, its data is stuck until someone moves the disk or restores a copy. Keep backups or replicas on other machines.
- **Growth stops at the box.** Capacity grows only as far as that server's slots and ports allow, and spare space on one server cannot help another. Pooling disks for many servers is the job of a [SAN](../SAN/Readme.md).

# Sources

- [SNIA Dictionary — Direct Attached Storage (DAS); block](https://www.snia.org/sites/default/files/SNIADictionaryV2015-1_0.pdf)
- [IBM — What is network attached storage (NAS)? DAS, NAS, and SAN compared](https://www.ibm.com/think/topics/network-attached-storage)
- [AWS — The difference between block, file, and object storage](https://aws.amazon.com/compare/the-difference-between-block-file-object-storage/)
- [Amazon EC2 — Instance store temporary block storage](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/InstanceStorage.html)
