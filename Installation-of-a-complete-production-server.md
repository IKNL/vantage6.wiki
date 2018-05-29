# Introduction
This page explains how to setup a production server. This includes both PyTaskManager and a (private) docker registry. The process encompasses the following steps:
 1. Preparing the installation directory and installing PyTaskManager
 2. Installing the docker runtime environment
 3. Setting up the registry
 4. Getting certificates
 5. Installing Apache2 (or another webserver that can proxy requests)

The following steps assume debian (stretch) or ubuntu (16.04) and need to be run with `sudo` or as `root`! Also, don't forget to replace `distributedlearning.ai` with the domain you're using ;-).

# Preparing the installation directory and installing PyTaskManager

```bash
# !! RUN AS ROOT !!

# Create a directories to hold the docker authentication files and the registry data
mkdir -p /opt/distributedlearning.ai/docker-registry/auth
mkdir -p /opt/distributedlearning.ai/docker-registry/data

# Download the PyTaskManager (ptm) server software
cd /opt/distributedlearning.ai
git clone https://github.com/mellesies/pytaskmanager.git
cd /opt/distributedlearning.ai/pytaskmanager
git checkout master

# Note that ptm requires python3, so make sure it's installed
apt install python3 python3-pip

# Install the package as editable (-e)
python3 -m pip install -e .
```

# Installing the Docker runtime environment
The Docker runtime environment is needed to run the registry: the registry is actually an image.
```bash
# Install packages to allow apt to use a repository over HTTPS:
sudo apt-get install apt-transport-https ca-certificates curl software-properties-common

# Add Docker’s official GPG key:
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

# Add the repository
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"

# Update the cache & install docker-ce
sudo apt-get update
sudo apt-get install docker-ce docker-compose
```

# Setting up the registry
Setting up the registry involves creating the users/groups files and making sure docker runs the 'registry' image/container.

## Creating users and groups
The registry not use HTTPS/SSL since its running behind Apache2 (which does use SSL). Additionally Apache2 will take care of authentication/authorization (as defined above). The simplest form of authentication is HTTP Basic Authentication. This requires an htpasswd file which can be created in one of two ways:

```bash
# Make sure we're in the right place 
cd /opt/distributedlearning.ai/docker-registry/auth/

# 1. Using htpasswd directly when apache2-utils is installed 
apt-get install apache2-utils

# This creates the users user1 and user2. The switches have the following meaning:
# -B use bcrypt, -b get password from the command line, -n echo result to STDOUT
htpasswd -Bbn user1 ***** > auth/htpasswd
htpasswd -Bbn user2 ***** >> auth/htpasswd

# This creates the group "pusher" with the users `user1` and `user2`
echo "pusher: user1 user2" > auth/groups
```

## Running the registry
It is possible to run the registry through docker-compose or using the docker run/start commands. We're currently using docker compose which requires a YAML file with the configuration, called `docker-compose.yml`. 

```bash
# Make sure we're in the right directory 
cd /opt/distributedlearning.ai/docker-registry/

# Edit/create the docker compose file
vi docker-compose.yml
```

docker-compose.yml:
```yaml
registry:
  restart: always
  image: registry:2
  ports:
    - 5001:5000
  volumes:
    - /opt/distributedlearning.ai/docker-registry/data:/var/lib/registry
```

The registry can then be stopped & started using the following commands from the directory that contains the above YAML file:
 * start: docker-compose up -d
 * stop: docker-compose down

```bash
# Start the registry
docker-compose up -d
```

# Getting certificates
To get the certificates, we're using Let's Encrypt. Note that a domain name for the server is required; we're currently using distributedlearning.ai. The following should set things up:

```bash
# Install certbot & generate certificates
# See: https://certbot.eff.org/lets-encrypt/ubuntutyakkety-other
apt-get install software-properties-common
add-apt-repository ppa:certbot/certbot
apt-get update
apt-get install certbot

# Follow the instructions from certbot
certbot certonly -d distributedlearning.ai -d api.distributedlearning.ai -d docker-registry.distributedlearning.ai -d www.distributedlearning.ai

Installing Apache2
Apache is used to run the pytaskmanager API as a WSGI app as a proxy for the docker registry. For the registry it also handles authentication.
# Get the required packages installed 
apt-get install apache2 libapache2-mod-wsgi-py3

# Enable the modules required
a2enmod proxy proxy_http wsgi auth_basic authn_core authn_file authz_core authz_groupfile

# Create the apache2 file that contains the virtual hosts:
vi /etc/apache2/sites-available/pytaskmanager.conf
```

Paste in the following contents:
```apache
<VirtualHost *:443>
    ServerName distributedlearning.ai
    ServerAlias www.distributedlearning.ai
    
    SSLEngine on
    SSLCertificateFile /etc/letsencrypt/live/distributedlearning.ai/cert.pem
    SSLCertificateKeyFile /etc/letsencrypt/live/distributedlearning.ai/privkey.pem
    SSLCertificateChainFile /etc/letsencrypt/live/distributedlearning.ai/fullchain.pem

    DocumentRoot /var/www/html
    
    <Directory /var/www/html>
        Allow from all
        Require all granted
    </Directory>
</VirtualHost>

<VirtualHost *:443>
    ServerName api.distributedlearning.ai
    
    WSGIDaemonProcess ptm user=ptm group=ptm threads=1 home=/home/ptm
    WSGIProcessGroup ptm
    WSGIPassAuthorization on

    WSGIScriptAlias / /opt/distributedlearning.ai/pytaskmanager/pytaskmanager/server/server.wsgi
    
    SSLEngine on
    SSLCertificateFile /etc/letsencrypt/live/distributedlearning.ai/cert.pem
    SSLCertificateKeyFile /etc/letsencrypt/live/distributedlearning.ai/privkey.pem
    SSLCertificateChainFile /etc/letsencrypt/live/distributedlearning.ai/fullchain.pem
    
    <Directory /opt/distributedlearning.ai/pytaskmanager/pytaskmanager/server>
        Allow from all
        Require all granted
    </Directory>
</VirtualHost>


<VirtualHost *:443>
    ServerName docker-registry.distributedlearning.ai
    
    SSLEngine on
    SSLCertificateFile /etc/letsencrypt/live/distributedlearning.ai/cert.pem
    SSLCertificateKeyFile /etc/letsencrypt/live/distributedlearning.ai/privkey.pem
    SSLCertificateChainFile /etc/letsencrypt/live/distributedlearning.ai/fullchain.pem

    Header always set "Docker-Distribution-Api-Version" "registry/2.0"
    Header onsuccess set "Docker-Distribution-Api-Version" "registry/2.0"
    RequestHeader set X-Forwarded-Proto "https"
    
    ProxyRequests off
    ProxyPreserveHost on
    ProxyPass /error/ !
    ProxyPass / http://127.0.0.1:5001/
    ProxyPassReverse / http://127.0.0.1:5001/
    
    <Location /v2>
      Order deny,allow
      Allow from all
      AuthName "Registry Authentication"
      AuthType basic
      AuthUserFile "/opt/distributedlearning.ai/docker-registry/auth/htpasswd"
      AuthGroupFile "/opt/distributedlearning.ai/docker-registry/auth/groups"

      # Read access to authentified users
      <Limit GET HEAD>
        Require valid-user
      </Limit>

      # Write access to docker-deployer only
      <Limit POST PUT DELETE PATCH>
        Require group pusher
      </Limit>

    </Location>
</VirtualHost>
```

```bash
# Start Apache ...
service apache2 start
```