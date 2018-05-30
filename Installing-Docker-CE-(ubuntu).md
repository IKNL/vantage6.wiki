The Docker runtime environment is needed to run the registry: the registry is actually an image that's instantiated as a container. The runtime is also needed to run the node software (`ptm node start`)

The following commands add the Docker repository to apt's sources.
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
sudo adduser <youruser> docker
```

After this last step you'll need to logout and login again to update your group settings: you won't be able to use `docker` otherwise!

