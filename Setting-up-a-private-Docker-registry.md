# Setting up a private Docker registry

Setting up a private registry is as straightforward as running a Docker image:
```bash
# Start the registry and make sure it's started when Docker's started
docker run -d -p 5001:5000 --restart=always --name registry registry:2

# Make sure we can push to the local registry
docker pull hello-world
docker image tag hello-world localhost:5001/hello-world
docker push localhost:5001/hello-world

# Killing the registry is done as follows:
#   docker container stop registry
#   docker container rm -v registry
```

By default the registry doesn't perform any type of access control and it works over an unencrypted HTTP connection. While this is fine for testing on a local (virtual) machine, production deployment should support those features. More information on installing and securing a private registry can be found on the Docker website: [docker.com](https://docs.docker.com/registry/deploying/).