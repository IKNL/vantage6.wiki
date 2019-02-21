# Installation of a VirtualBox Virtual Machine

## Download the necessary files
* Download VirtualBox from https://www.virtualbox.org
* Download the installation image from _one_ of the following sources:
  * Ubuntu: [Ubuntu Server 18](https://www.ubuntu.com/download/server)
  * Debian: [Debian 10](https://www.debian.org/devel/debian-installer/)
  * CentOS: [CentOS 7](https://www.centos.org/download/)

Please note that the ppDLI software requires Python ≥ **3.6**. The current release of Debian stable (9, stretch) only supports Python **3.5** out of the box and is therefore **not** recommended.

## Install VirtualBox
Installing VirtualBox is fairly straightforward. However, to prepare for the following step, we need to create a host-only network.

* Goto global tools -> network (on macOS you can also find the "Host Network Manager" in the File menu)
* Click the icon to create a new host only network and call it `vboxnet0`
* Make sure the `dhcp` server is enabled (which should be the case by default)

## Create a new Virtual Machine
Downloading Docker images eats up disk space fast. Therefore it is recommended to create a VM with a sufficiently large hard disk. We generally use the following specifications:
* 2048 Mb RAM (will probably work with as little as 1024 Mb)
* 40 Gb HDD (dynamically allocated is fine)
* Two network adapters:
  * Adapter 1: NAT
  * Adapter 2: host-only (set to `vboxnet0`)

## Install the operating system
Load the `.iso` you downloaded earlier into the virtual DVD-drive and boot the machine. 
* It is recommended to enable/install `sshd` for easy access and for uploading files using `scp` to the VM. 
* Installing a graphical desktop environment is *not* necessary. 

## Post-installation steps

### CentOS

On CentOS the second ethernet adapter is not enabled by default. It can be enabled using the following commands:

```bash
# Enable enp0s8 on boot
sudo sed -i -e 's/BOOT=no/BOOT=yes/g' /etc/sysconfig/network-scripts/ifcfg-enp0s8
sudo ifup enp0s8
```
