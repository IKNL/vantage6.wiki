# Installation
The software consists of a client and a server. Details for the installation are listed below.

## Server installation (macOS / linux)

```bash
# Modify as needed ;-)
export INSTALL_DIR=/tmp
git clone https://github.com/mellesies/pytaskmanager.git
cd pytaskmanager

# Installing the package will make the command line utililty 'ptm' available.
# You generally need super user privileges.
# Using the '-e' flag will install the package in editable mode
sudo pip install -e .

# Test ... not strictly necessary
ptm test

# Create a server instance in the directory $INSTALL_DIR/server
cd $INSTALL_DIR
ptm create server --location=server
cd server

# This will load some initial data into the database, including users/clients.
# Take note/copy one of the API-keys that are generated and listed in the output!
ptm load fixtures

# Start the server. Listens on http://localhost:5000 by default.
ptm run server
```

## Client installation (macOS / linux)
```
# Modify as needed ;-)
export INSTALL_DIR=/tmp
export EDITOR=vi

# Create a client instance in the directory $INSTALL_DIR/client
cd $INSTALL_DIR
ptm create client --location=client

# Edit client/config.yaml and paste in the API-key that you copied when running
# 'ptm load fixtures'.
cd client
$EDITOR config.yaml

# Run the client (while having the server running in a separate terminal)
ptm run client
```