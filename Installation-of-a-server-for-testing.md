## Introduction
This page helps you setup a local server for testing. Installing the software encompasses the following steps:
 1. Installing the docker runtime environment
 2. Setting up the registry
 3. Downloading and installing the PyTaskManager python3 package

There are several ways to go about this:
 1. Using a Virtual Machine (VM)
 2. Installing the software on a physical machine

*If you don't feel like going through the entire setup process, you can download a VirtualBox VM prepared by us.*

## Optional: Installing a virtual machine using VirtualBox
This step is optional, but if you want to do some testing it might be useful to install the software in a virtual machine (VM). It does require a little know-how on installing linux.

First download and install VirtualBox from https://www.virtualbox.org/wiki/Downloads. Then select which path to follow: 
1. Importing a pre-installed VM with the server, node and registry software
2. A clean/custom installation

### Using the pre-installed VM
See [[The preinstalled VirtualBox VM]]

### Clean/custom installation
See [[Setting up a Virtual Machine]] and then continue with the installation of Docker CE and PyTaskmanager as detailed below.

# Doing a clean/custom install
Please note that the following steps assume debian (9.4 Stretch) or Ubuntu (16.04) which you will have if you installed a VM explained in the optional step above. 

### Step 1: Installing Docker CE on debian or Ubuntu
For debian see [[Installing Docker CE (debian)]]
For Ubuntu see [[Installing Docker CE (ubuntu)]]

### Step 2: setting up an unsecured (local) registry
See [[Setting up an unsecured registry]]

### Step 3: installing PyTaskManager
PyTaskManager is installed/distributed as a Python3 package. This package contains the executable for both the server and the node. If you're using a VM as explained above, login using SSH and continue the installation. Otherwise make sure that your user is in the `docker` group and can run docker.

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

Running the server for the first time will have created the configuration file `/etc/xdg/pytaskmanager/server/default.yaml`. The defaults should be appropriate for running locally. The server can be stopped using Ctrl-C.

### Step 4: Configuring the node
The Node software connects to the (local) data source and executes the computation requests that researchers create. Create the file `~/.config/pytaskmanager/client/default.yaml` with the following contents:
```yaml
application:
  api_key: <api-key> # For testing use the key for 'SouthParkCancerRegister - The Useless Consortium Client'
  server_url: http://localhost:5000
  api_path: '/api'
  server_entry_point: /api/token
  delay: 30 # seconds
  task_dir: tasks
  docker_host: 127.0.0.1
  database_uri: path/to/file.csv

  logging:
      level:        DEBUG                  # Can be on of 'DEBUG', 'INFO', 'WARNING', 'ERROR', 'CRITICAL'
      file:         client.log       # Filename of logfile
      use_console:  True                   # Log output to the console?
      backup_count: 5                      # Number of logs to keep
      max_size:     1024                   # Specified in kB (i.e. 1024 means a maximum file size of 1MB)
      format:       "%(asctime)s - %(name)-14s - %(levelname)-8s - %(message)s"
      # datefmt:      "%Y-%m-%d %H:%M:%S"
      datefmt:      "%H:%M:%S
```

Now you should be able to start the node with the following command:
```bash
# Fixme: need to refactor 'client' to 'node'
ptm client start
```

