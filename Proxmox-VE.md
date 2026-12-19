Proxmox technology allows users to create virtual machines and containers. This means that if we need to deploy a server infrastructure with multiple servers, containers, storage systems, and other resources, Proxmox provides the tools to manage everything in one place.

It supports hardware-assisted virtualization, which allows virtual machines to run with near-native performance, as if they were running on physical hardware. This is much more efficient than traditional software-based hardware emulation.

- KVM: Provides hardware-assisted virtualization using CPU technologies such as Intel VT-x or AMD-V.
- LXC: Provides OS-level containerization by sharing the host's Linux kernel.
- Proxmox VE: Combines KVM and LXC, allowing you to manage both virtual machines and containers through one platform.


***


* [Introduction](https://pve.proxmox.com/pve-docs/chapter-pve-intro.html)
* [Installing Proxmox VE](https://pve.proxmox.com/pve-docs/chapter-pve-installation.html)
* [Host System Administration](https://pve.proxmox.com/pve-docs/chapter-sysadmin.html)
* [Graphical User Interface](https://pve.proxmox.com/pve-docs/chapter-pve-gui.html)
* [Cluster Manager](https://pve.proxmox.com/pve-docs/chapter-pvecm.html)
* [Proxmox Cluster File System (pmxcfs)](https://pve.proxmox.com/pve-docs/chapter-pmxcfs.html)
* [Proxmox VE Storage](https://pve.proxmox.com/pve-docs/chapter-pvesm.html)
* [Deploy Hyper-Converged Ceph Cluster](https://pve.proxmox.com/pve-docs/chapter-pveceph.html)

***

Commands

| Command | Description | Links |
| -------- | -------- | -------- | 
| lscpu    | Display information about the CPU architecture | [link](https://man7.org/linux/man-pages/man1/lscpu.1.html)

Useful links

- [Qemu-guest-agent](https://pve.proxmox.com/wiki/Qemu-guest-agent)
