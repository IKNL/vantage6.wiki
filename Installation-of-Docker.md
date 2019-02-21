# Installation of Docker

This page aims to get you started with the installation of Docker.

## macOS
Download Docker from [docker.com](https://hub.docker.com/editions/community/docker-ce-desktop-mac) and follow the instructions.

## Windows
Download Docker from [docker.com](https://hub.docker.com/editions/community/docker-ce-desktop-windows) and follow the instructions.

## Debian
Unfortunately Docker is not available in Debian 9 (stretch) by default, so we'll have to add a package repository to `apt`. We'll start by installing sudo as this is needed later on. Don't forget to replace `<username>` with the username you're using.
```bash
# Install sudo (run as root)
apt install sudo
addgroup <username> sudo
```

After installing `sudo` you'll need to logout and login again for group membership to take effect. When this is done, we can proceed to install Docker. This has been automated by a shell-script from docker.com.

```bash
# Install Docker (run as regular user with sudo powers)
sudo apt install curl
curl -sSL https://get.docker.com/ | sh
addgroup $(whoami) docker
```

After installing the `docker` command you'll need to logout and login again for group membership to take effect. Then you can test your installation with the following command:

```bash
# Test the installation
docker run hello-world
```

## Ubuntu
Ubuntu 18 comes with a repository that includes Docker. Installing should be as easy as running the following steps:

```bash
# Install Docker (run as regular user with sudo powers)
sudo apt install docker.io
sudo addgroup docker
sudo addgroup $(whoami) docker
```


## CentOS
```bash
# Run as regular user with sudo powers
# Install prerequisites and the repository with rpm files
sudo yum install -y yum-utils device-mapper-persistent-data lvm2
sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo

# Install Docker
sudo yum install -y docker-ce
sudo systemctl enable docker.service
sudo systemctl start docker.service

# Make sure our current user can run docker
sudo usermod -aG docker $(whoami)
```