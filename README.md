
## VMware Workstation:

VMware Workstation is a type 2 hypervisor (runs on top of an existing OS) that allows you to run multiple virtual machines (VMs) on a single physical computer. It’s popular for software development, testing, labs, and learning environments because it can simulate full operating systems with their own virtual hardware.


### Key Features

#### Virtual Machine Management
- Create VMs with custom CPU, RAM, disk size, and network settings.
- Support for multiple guest operating systems (Windows, Linux, BSD, and more).
- Snapshots: Save VM state and revert back later.
- Linked Clones: Create VMs based on snapshots to save disk space.


#### Networking Options
- Bridged: VM appears on the same network as the host.
- NAT: VM shares the host’s IP address.
- Host-Only: Isolated network between host and VM.
- Custom VLANs via VMware Virtual Network Editor.


#### Shared Resources
- Drag-and-drop file sharing between host and guest.
- Shared folders for continuous access to host files.
- Clipboard sharing for copy-paste between systems.
- USB device passthrough.


#### Advanced Options
- Encrypted VMs with password protection.
- Support for nested virtualization (run a hypervisor inside a VM).
- Virtual Trusted Platform Module (vTPM) for Windows 11 compliance.
- GPU acceleration for 3D graphics.



### Default VMware Virtual Networks:

When VMware Workstation is installed, it creates these by default:

| VMnet      | Name      | Type                                          |
| ---------- | --------- | --------------------------------------------- |
| **VMnet0** | Bridged   | Connects VMs to the physical network.         |
| **VMnet8** | NAT       | VM uses host’s IP for external communication. |
| **VMnet1** | Host-Only | Isolated network between host and VM.         |



### Types of VMware Workstation Networks:

| Mode                                  | How It Works                                                                                                                       | When to Use                                                   |
| ------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------- |
| **Bridged**                           | VM’s virtual NIC is connected directly to the physical network via the host’s NIC. VM gets its own IP from your LAN’s DHCP server. | When the VM needs to behave like a real machine on your network (e.g., visible to other devices). |
| **NAT (Network Address Translation)** | VM shares the host’s IP. VMware Workstation runs a virtual NAT service that forwards traffic.                                      | When you need internet access but don’t want the VM directly exposed to the LAN.  |
| **Host-Only**                         | Creates an isolated private network between the host and VMs. No internet access unless you manually route it.                     | For secure labs and testing without external exposure.         |
| **Custom / VMnet**                    | You can create multiple virtual networks with their own DHCP ranges, VLANs, or routing rules.                                      | For simulating complex multi-subnet or enterprise-like setups. |



### Networking Diagram:
Here’s a simple visual of how VMware Workstation networks work:

![alt text](./assets/01.vmware-net-topology.png)




---
---


## VMware Workstation shared disk between two VMs:


### Creating the Shared Disk on `node1`:

1. Select your VM `node1` - `Edit virtual machine settings` - click `Add...` - select `Hard Disk`: 
    - Next
        - [✔] `SCSI` (not SATA or IDE)
    - Next
        - [✔] `Create a new virtual disk`
    - Next 
        - Maximum disk size (GB): `20`
        - [✔] `Allocate all disk space now`
        - [✔] `Store virtual disk as a single file`
    - Next 
        - Disk file: `E:\vm-vmware\shared-disk\ocr1.vmdk` [Browse...]
        - click `Finish`
    - OK


![alt text](./assets/02.png)

![alt text](./assets/03.png)



2. Add shared data disk `data1.vmdk`: **30 GB**
    -  Disk file: `E:\vm-vmware\shared-disk\data1.vmdk` [Browse...]
    - click `Finish`




### Attach Shared Disks to VMs:


#### For Node1: 

Open VM directory to edit `.vmx` in Notepad and add (or edit) the entries:

```
scsi0:1.deviceType = "disk"
scsi0:1.fileName = "E:\vm-vmware\shared-disk\ocr1.vmdk"
scsi0:1.present = "TRUE"
scsi0:1.mode = "independent-persistent"
scsi0:1.sharedBus = "virtual"
scsi0:1.shared = "true"

scsi0:2.deviceType = "disk"
scsi0:2.fileName = "E:\vm-vmware\shared-disk\data1.vmdk"
scsi0:2.present = "TRUE"
scsi0:2.mode = "independent-persistent"
scsi0:2.sharedBus = "virtual"
scsi0:2.shared = "true"

diskLib.dataCacheMaxSize= "0"
disk.locking = "FALSE"
```


#### For Node2: 

Open VM directory to edit `.vmx` in Notepad and add (or edit) the entries:

```
scsi0:1.deviceType = "disk"
scsi0:1.fileName = "E:\vm-vmware\shared-disk\ocr1.vmdk"
scsi0:1.present = "TRUE"
scsi0:1.mode = "independent-persistent"
scsi0:1.sharedBus = "virtual"
scsi0:1.shared = "true"

scsi0:2.deviceType = "disk"
scsi0:2.fileName = "E:\vm-vmware\shared-disk\data1.vmdk"
scsi0:2.present = "TRUE"
scsi0:2.mode = "independent-persistent"
scsi0:2.sharedBus = "virtual"
scsi0:2.shared = "true"

diskLib.dataCacheMaxSize= "0"
disk.locking = "FALSE"
```



#### Verify:

_On node1:_
```
lsblk

NAME        MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT
sda           8:0    0  100G  0 disk
├─sda1        8:1    0    2M  0 part
├─sda2        8:2    0    2G  0 part /boot
└─sda3        8:3    0   98G  0 part
  ├─ol-root 252:0    0   82G  0 lvm  /
  └─ol-swap 252:1    0   16G  0 lvm  [SWAP]
sdb           8:16   0   20G  0 disk
sdc           8:32   0   30G  0 disk
sr0          11:0    1 1024M  0 rom
```


_On node1:_
```
fdisk /dev/sdb
fdisk /dev/sdc
```



```
partprobe
```


_On node1:_
```
lsblk

NAME        MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT
sda           8:0    0  100G  0 disk
├─sda1        8:1    0    2M  0 part
├─sda2        8:2    0    2G  0 part /boot
└─sda3        8:3    0   98G  0 part
  ├─ol-root 252:0    0   82G  0 lvm  /
  └─ol-swap 252:1    0   16G  0 lvm  [SWAP]
sdb           8:16   0   20G  0 disk
└─sdb1        8:17   0   20G  0 part
sdc           8:32   0   30G  0 disk
└─sdc1        8:33   0   30G  0 part
sr0          11:0    1 1024M  0 rom
```



_On node2:_
```
lsblk

NAME        MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT
sda           8:0    0  100G  0 disk
├─sda1        8:1    0    2M  0 part
├─sda2        8:2    0    2G  0 part /boot
└─sda3        8:3    0   98G  0 part
  ├─ol-root 252:0    0   82G  0 lvm  /
  └─ol-swap 252:1    0   16G  0 lvm  [SWAP]
sdb           8:16   0   20G  0 disk
└─sdb1        8:17   0   20G  0 part
sdc           8:32   0   30G  0 disk
└─sdc1        8:33   0   30G  0 part
sr0          11:0    1 1024M  0 rom
```






### License:
This project is licensed under the MIT License.



