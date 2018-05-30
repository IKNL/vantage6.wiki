# Getting a Virtual Machine up and running

Follow the following steps to setup a virtual machine that is capable of running both Docker CE and the PyTaskManager infrastructure:
* Download debian (9.4 Stretch) from https://www.debian.org/distrib/netinst or use the [AMD64](https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-9.4.0-amd64-netinst.iso) link directly.
* Make sure there is a host-only network called `vboxnet0` available
* Create a new VM with the following specifications:
  * 4096 MB RAM
  * 16 GB Hard Disk (dynamically allocated)
  * Two network adapters:
    1. NAT
    2. Host-only adapter (`vboxnet0`)
* Mount the debian ISO in the (virtual) optical drive and start the VM to install debian linux. The installation will ask what to install:
  * Debian desktop environment: not recommended
  * SSH server: yes
  * standard system utilities: yes
* Login as `root` and execute the following:

```bash
apt update

# Install sudo and make sure your main user can use it
apt install sudo net-tools git python3 python3-pip
adduser <youruser> sudo

# Make sure the host-only adapter is configured by adding the following lines:
#  allow-hotplug enp0s8
#  iface enp0s8 inet dhcp
vi /etc/network/interfaces

# Bring up the newly configured interface
ifup enp0s8

# Check the ip address the machine received for enp0s8
# _probably_ 192.168.56.101
ifconfig
```

You should now be able to SSH to your virtual machine using the IP address you just looked up:
```bash
ssh youruser@192.168.56.101
```