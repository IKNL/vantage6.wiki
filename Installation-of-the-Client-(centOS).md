# Installing PyTaskManager Client on CentOS
Tested with [CentOS 7](https://www.centos.org)

## Preliminaries
If you're running CentOS on [VirtualBox](http://virtualbox.org), depending on the setup, the system requires 2 network interfaces: one for outbound (NAT) communication and one for communication with the host. The first network interface, enp0s3, is enabled by default, but enp0s8 is not.  Let's enable enp0s8.

```bash
# Run as root (or use sudo)!
sed -i -e 's/BOOT=no/BOOT=yes/g' /etc/sysconfig/network-scripts/ifcfg-enp0s8
ifup enp0s8
```

# Install Docker CE
The client needs to be able to run Docker, otherwise it cannot execute the images/containers that hold the distributed algorithms.

```bash
# Run as root (or use sudo)!
yum install -y yum-utils device-mapper-persistent-data lvm2
yum-config-manager \
  --add-repo \
  https://download.docker.com/linux/CentOS/docker-ce.repo
yum install -y docker-ce

systemctl start docker
```

Next, we need a user that can run the client. This could be root, but it doesn't have to be. The only requirement is that the user can execute the docker command. We're using the user `ptm` throughout this document.

This user also has access to the data that is made available for distributed learning.

```bash
# Run as root (or use sudo)!

# Create the user 'ptm'
adduser ptm

# Add the user to the group 'docker'; this grants access to the docker deamon.
usermod -a --groups docker ptm
passwd ptm

# This is just to a file to use for a proof of concept. Details on how it
# was created can be found here:
#   https://github.com/mellesies/dl_coxph/blob/DEV/datasetSplit.R
curl -o Dataset1.csv \
  https://raw.githubusercontent.com/mellesies/dl_coxph/DEV/Dataset1.csv
```


# Install Python3.6
Now let's install the required packages!
```bash
# Run as root (or use sudo)!
# Make sure we're up to date
yum -y update

# python3 is not available by default; we'll need to add upstream packages
yum -y install https://CentOS7.iuscommunity.org/ius-release.rpm

# Now we can install python3, along with git!
yum -y install git python36u python36u-pip
```

# Install PyTaskManager
```bash
# Run as root (or use sudo)!
# Install pytaskmanager as a package from GIT
pip3.6 install git+https://github.com/mellesies/pytaskmanager@master

# Check the ptm command now works
ptm
```

# Configure the client
The client requires a configuration file.

```bash
# Run as regular user 'ptm'
# Manually create a configuration file
mkdir -p /home/ptm/.config/pytaskmanager/client/
cat << EOD > /home/ptm/.config/pytaskmanager/client/default.yaml
application:
  api_key: # enter your API key here!
  server_url: https://api.distributedlearning.ai
  api_path: ''
  server_entry_point: /token
  delay: 30 # seconds
  task_dir: tasks
  docker_host: 127.0.0.1
  database_uri: /home/ptm/Dataset1.csv

  logging:
      level:        DEBUG # 'DEBUG', 'INFO', 'WARNING', 'ERROR', 'CRITICAL'
      file:         client.log
      use_console:  True
      backup_count: 5
      max_size:     1024 # in bytes
      format:       "%(asctime)s - %(name)-14s - %(levelname)-8s - %(message)s"
      datefmt:      "%H:%M:%S"
EOD

# Run the client
ptm client start

```
