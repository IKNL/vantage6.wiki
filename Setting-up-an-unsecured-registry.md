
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
