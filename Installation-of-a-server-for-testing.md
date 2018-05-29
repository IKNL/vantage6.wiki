# Introduction
This page explains how to setup a local server for testing. This includes both PyTaskManager and an (unsecured) docker registry. The process encompasses the following steps:
 1. Preparing the installation directory and installing PyTaskManager
 2. Installing the docker runtime environment
 3. Setting up the registry

The following steps assume debian (stretch) or ubuntu (16.04) and need to be run with `sudo` or as `root`! Also, don't forget to replace `distributedlearning.ai` with the domain you're using ;-).

# Install a virtual machine using VirtualBox
This step is optional, but if you want to do some testing it might be useful to install the software in a virtual machine (VM). It requires a little know-how on installing linux.

First download and install VirtualBox from https://www.virtualbox.org/wiki/Downloads. Then select which path to follow: 
1. Importing a pre-installed VM
2. A clean/custom installation

## Option 1: importing a pre-installed VM
Download the VM from ...

## Option 2: clean/custom install
### Step 1: getting the machine up and running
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


### Step 2: installing PyTaskManager
PyTaskManager is installed/distributed as a Python3 package. This package contains the executable for both the server and the node. Log in to the VM using SSH, continue the installation:
```bash
git clone https://github.com/IKNL/pytaskmanager.git
cd pytaskmanager
git checkout DEV
sudo pip3 install -e .
```

We should configure the server. Running the following commands creates a number of default users and nodes and then starts the server. Take note of the API-keys that are generated (but don't worry, you can look them up in the SQLite database if you need to).
```bash
sudo ptm server load_fixtures
sudo ptm server start
```


### Step 3: installing Docker CE
The Docker runtime environment is needed to run the registry: the registry is actually an image that's instantiated as a container. The runtime is also needed to run the node software (`ptm node start`)
```bash
# Install packages to allow apt to use a repository over HTTPS:
sudo apt-get install apt-transport-https ca-certificates curl software-properties-common

# Add Docker’s official GPG key:
curl -fsSL https://download.docker.com/linux/debian/gpg | sudo apt-key add -
# If you're using Ubuntu:
#   curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -


# Add the repository
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/debian $(lsb_release -cs) stable"
# If you're using Ubuntu:
#   sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"

# Update the cache & install docker-ce
sudo apt-get update
sudo apt-get install docker-ce docker-compose
sudo adduser <youruser> docker
```

After this last step you'll need to logout and login again to update your group settings: you won't be able to use `docker` otherwise!


### Step 4: setting up an unsecured (local) registry
```bash
# Start the registry and make sure it's started when Docker's started
docker run -d -p 5001:5000 --restart=always --name registry registry:2

# Killing the registry is done as follows:
#   docker container stop registry
#   docker container rm -v registry

# Make sure we can push to the local registry
docker pull hello-world
docker image tag hello-world localhost:5001/hello-world
docker push localhost:5001/hello-world
```

