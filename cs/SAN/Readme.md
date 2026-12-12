# SAN

<sub>[Back to Computer Science](../Readme.md#content)</sub>

**A SAN (storage area network)** is a separate, fast network that connects servers to shared storage arrays and carries **disk blocks**, not files. The array carves its disks into virtual disks called **logical units**, each addressed by a **LUN** (logical unit number); people usually call the virtual disk itself "a LUN". A server sees its LUN as a local disk, such as `/dev/sdb`, and puts its own file system on it.

Compare it with its siblings: [DAS](../DAS/Readme.md) is a disk inside one server, and [NAS](../NAS/Readme.md) shares finished files by name.

## How it works

The same online shop now runs two database servers, `db-1` and `db-2`, and one storage array.

1. The storage team creates **LUN 7** on the array and lets only `db-1` see it.
2. `db-1` discovers LUN 7 over the SAN and logs in to it. Linux shows it as a new disk.
3. `db-1` formats it once (`mkfs.ext4`) and mounts it, exactly as it would a disk in its own case.
4. When PostgreSQL saves an order, `db-1`'s file system turns that into block commands such as "write block 81 920", and the SAN carries them to the array.

The diagram has two networks with their own dashed borders: the ordinary LAN at the top, where app servers send SQL, and the SAN below, which only servers and storage join. The file system boxes sit inside each server; the array only ever sees numbered blocks.

![san-shared-blocks.svg](images/san-shared-blocks.svg)

Two common ways to build the SAN:

- **Fibre Channel:** its own cables and switches, the classic enterprise choice.
- **iSCSI:** the same SCSI disk commands sent over ordinary TCP/IP and Ethernet.

A Java analogy: a LUN is like a raw `ByteBuffer`. You read and write at positions and build your own structure on top; the array has no idea what a file is.

## Why use it

- **Pooled storage.** Many servers draw capacity from one array, so spare space is not stuck inside one box as with [DAS](../DAS/Readme.md).
- **Storage outlives the server.** If `db-1` is replaced, LUN 7 can be given to the new server, which mounts it and finds the data.
- **Cloud example.** An Amazon **EBS** volume behaves the same way from the server's side: a block device that is used like a physical hard drive and persists independently of the instance.

## Important limit

**Sharing a LUN is not sharing files.** Ordinary file systems such as ext4 and XFS are not designed to be mounted by several servers at once: each server caches and changes blocks without telling the other. To share one LUN, use a clustered file system; to share files simply, use a [NAS](../NAS/Readme.md).

# Sources

- [SNIA — What is a storage area network (SAN)?](https://snia.org/education/storage_networking_primer/san/what_san)
- [SNIA Dictionary — Storage Area Network](https://snia.org/education/online-dictionary/term/storage-area-network)
- [RFC 7143 — iSCSI: SCSI over TCP, initiators, targets, logical units, and LUNs](https://www.rfc-editor.org/rfc/rfc7143.html)
- [IBM — What is a storage area network (SAN)? Fibre Channel and iSCSI](https://www.ibm.com/topics/storage-area-network)
- [Red Hat — Configuring an iSCSI initiator: discovery, login, mkfs, and mount](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/managing_storage_devices/configuring-an-iscsi-initiator_managing-storage-devices)
- [Red Hat — Configuring an iSCSI target: LUNs and ACLs](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/managing_storage_devices/configuring-an-iscsi-target)
- [Amazon EBS — EBS volumes](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volumes.html)
- [Amazon EBS — Multi-Attach and clustered file systems](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volumes-multi.html)
