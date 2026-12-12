# Hypervisor

<sub>[Back to Computer Science](../Readme.md#content)</sub>

A **hypervisor**, also called a virtual machine monitor (VMM), is software that splits one physical computer into several **virtual machines (VMs)**. It gives each VM a share of the real CPU cores, memory, disk, and network, and keeps the VMs apart. Each VM boots its own operating system, the **guest OS**, as if it had a whole computer to itself.

## How it works

Take one physical server, `host-1`. Its hypervisor runs three VMs: `web-vm` (a Java app on Ubuntu), `db-vm` (PostgreSQL on Ubuntu), and `win-vm` (a .NET app on Windows Server). Each VM gets a slice, such as 4 virtual CPUs and 16 GB of memory, plus virtual devices: a disk and a network card that are really pieces of `host-1`'s hardware.

1. Ordinary guest instructions, such as Java code adding two numbers, run directly on the real CPU.
2. When a guest touches a device, for example `db-vm` writing to its disk, the CPU's virtualization extensions (Intel VT-x, AMD-V) pause the guest and hand control to the hypervisor. This switch is a **VM exit**.
3. The hypervisor performs the write on the real disk for that VM, then resumes the guest where it stopped.

There are two kinds, shown side by side; read each stack from the bottom up. **Type 1 (bare metal)** runs directly on the hardware. **Type 2 (hosted)** is an ordinary app on a desktop OS.

| | Type 1 (bare metal) | Type 2 (hosted) |
| --- | --- | --- |
| **Runs on** | the hardware | a host OS such as macOS or Windows |
| **Examples** | VMware ESXi, Microsoft Hyper-V, KVM (and the KVM-based AWS Nitro hypervisor) | Oracle VirtualBox, VMware Workstation |
| **Typical use** | data centers and clouds | running Ubuntu on a developer's laptop |

![hypervisor-type-1-vs-type-2.svg](images/hypervisor-type-1-vs-type-2.svg)

A Java analogy: Tomcat gives each web app its own class loader, so two apps can use different versions of one library without seeing each other, while one JVM owns the real resources. A hypervisor does the same one level lower, with whole operating systems. Unlike the JVM, it interprets nothing: guest machine code runs on the real CPU.

## Why use it

- **Better use of hardware.** One large server runs many small workloads instead of each idling on its own box.
- **Isolation.** Each VM has its own kernel, so a crash in `web-vm` does not take down `db-vm`.
- **Mixed systems.** Linux and Windows guests share one machine.
- **Cloud example.** Every Amazon EC2 instance is a VM. Since the C5 instance type (2017), EC2's Nitro System uses a minimal hypervisor based on KVM, the hypervisor built into the Linux kernel. In KVM each VM is an ordinary Linux process, scheduled like any other (see [Preemptive multitasking](../Preemptive%20multitasking/Readme.md)).

## Important limits

- **Overhead.** Every VM boots and keeps a full OS in memory, and every VM exit costs time, so device-heavy work runs slower than on bare metal.
- **Not a container.** A container shares the host's kernel and starts in moments; a VM brings its own kernel and gives a stronger wall. See [Container fundamentals](../../k8s/Container%20fundamentals/Readme.md).

# Sources

- [AWS — The difference between Type 1 and Type 2 hypervisors](https://aws.amazon.com/compare/the-difference-between-type-1-and-type-2-hypervisors)
- [Oracle VirtualBox manual — Details about hardware virtualization (VT-x, VM entry and VM exit)](https://docs.oracle.com/en/virtualization/virtualbox/6.0/admin/hwvirt-details.html)
- [KVM project — Main page](https://www.linux-kvm.org/page/Main_Page)
- [Red Hat — What is KVM?](https://www.redhat.com/en/topics/virtualization/what-is-KVM)
- [AWS whitepaper — The Security Design of the AWS Nitro System: The Nitro System journey](https://docs.aws.amazon.com/whitepapers/latest/security-design-of-aws-nitro-system/the-nitro-system-journey.html)
