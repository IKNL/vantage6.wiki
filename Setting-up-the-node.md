# Setting up the node

It is assumed that Docker and the ppDLI Python package have been successfully installed. If not, have a look at previous steps described in [[Installation of Docker]] and [[Installation of the ppDLI Python package]].

## Configuring the node
In order to locate the nodes (default) configuration file, the following command can be used:
```bash
# Activate the Python virtual environment
source ~/venv/ppDLI/bin/activate

# Run the command to find the location of the configuration file
ptm node config_location
```

In most Linux environments, the previous command will return ".config/pytaskmanager/node/default.yaml". Open this file with your favourite text editor (e.g. `nano` or `vim`) and add the `api_key` and `server_url` that are appropriate for the server you're connecting to. The key `database_uri` can either point to a (local) file or contain the URI to a database. 

Please note supporting file/database connections is up to the individual algorithms. For example, the _current_ implementation of the distributed Cox Proportional Hazards algorithm ([dCoxPH](https://github.com/IKNL/dcoxph)) _only_ supports CSV files.

```bash
# Edit the node's configuration file
vim .config/pytaskmanager/node/default.yaml
```

The configuration file itself contains [yaml](https://yaml.org) and uses _spaces_ for indentation. It should look like this:
```yaml
application:
  api_key: 
  server_url: https://api-test.distributedlearning.ai
  port: 
  api_path: ''
  server_entry_point: /token

  delay: 10 # seconds
  task_dir: tasks
  docker_host: 127.0.0.1
  
  database_uri: 
  databases:

  logging:
      level:        DEBUG                  # Can be on of 'DEBUG', 'INFO', 'WARNING', 'ERROR', 'CRITICAL'
      file:         test.log               # Filename of logfile
      use_console:  True                   # Log output to the console?
      backup_count: 5                      # Number of logs to keep
      max_size:     1024                   # Specified in kB (i.e. 1024 means a maximum file size of 1MB)
      format:       "%(asctime)s - %(name)-16s - %(levelname)-8s - %(message)s"
      datefmt:      "%H:%M:%S"
```

## Starting the node
Once the node is configured, the following command can be used to start it:
```bash
# If needed: activate the Python virtual environment
source ~/venv/ppDLI/bin/activate

# Start the node
ptm node start
```
