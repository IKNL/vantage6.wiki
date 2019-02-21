# Installation of ppDLI Python package
Installation of the ppDLI packages has a few requirements, the most important one being Python ≥ 3.6. Older versions of Python will **not** work, due to the use of [f-strings](https://docs.python.org/3.6/reference/lexical_analysis.html#f-strings). 

Depending on your platform, this isn't an issue. However, the current stable release of Debian (Debian 9, stretch) only sports Python3.5 out of the box. It is therefore recommended to use Ubuntu 18 or Debian _testing_ (Debian 10, buster) to avoid having to install backports.

## Unix/Linux (Debian/Ubuntu/CentOS/macOS)

### Prerequisites
Installing the ppDLI-package requires:

* `git` to be installed
* Python3.6 (and `pip3`) 
* the Python headers to be installed
* `gcc` to be installed
* virtual python environments to be supported

To meet these requirements, it helps to have the `sudo` command available. The instructions below will help you meet the prerequisite requirements.

#### Ubuntu

```bash
# Run as regular user with sudo powers
# Sudo is installed by default on Ubuntu.
# Install Python3 basics
sudo apt install python3-venv
sudo apt install python3-pip
sudo apt install python3-dev

# Install gcc
sudo apt install gcc

# Install git
sudo apt install git
```

#### Debian

##### Installing sudo
Don't forget to replace `<username>` with the username you're using. After installation you need to logout and log back in again to update group memberships.
```bash
# Run as root (e.g. by running `su -` when you logged in as a regular user)
# Install sudo
apt install sudo
addgroup <username> sudo
```

##### Installing Python basics
```bash
# Run as regular user with sudo powers
# Install Python3 basics
sudo apt install python3-venv
sudo apt install python3-pip
sudo apt install python3-dev

# Install gcc
sudo apt install gcc

# Install git
sudo apt install git
```

#### CentOS

```bash
# Install Python3 basics (run as regular user with sudo powers)
sudo yum -y update
sudo yum -y install https://centos7.iuscommunity.org/ius-release.rpm
sudo yum -y install python36u python36u-devel
sudo ln -s /bin/python3.6 /bin/python3

# Install gcc
sudo yum -y install gcc

# Install git
sudo yum -y install git
```

### Create a virtual Python environment
```bash
mkdir venv
python3 -m venv venv/ppDLI
source venv/ppDLI/bin/activate
pip install --upgrade pip
```

### Install the package
If you just want to use the `ptm` command, you can install the package by issuing the following command:
```bash
pip install git+https://github.com/IKNL/ppDLI.git@DEV
```

Alternatively, you can clone the package manually and install it in editable mode:
```bash
git clone https://github.com/IKNL/ppDLI.git
cd ppDLI
git checkout DEV
pip install -e . 
```
