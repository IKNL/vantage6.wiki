# Setting up the server

It is assumed that the ppDLI Python package has been successfully installed. If not, have a look at previous steps described in [[Installation of the ppDLI Python package]].

Note that having Docker installed is not strictly necessary to run the server. However, it is needed if you want to run a private registry on the same machine. See [[Installation of Docker]] for details.

## Configuring the server
In order to locate the server's (default) configuration file, the following command can be used:
```bash
# Activate the Python virtual environment
source ~/venv/ppDLI/bin/activate

# Run the command to find the location of the configuration file
ptm server config_location
```

In most Linux environments, the previous command will return ".config/pytaskmanager/server/default.yaml". Open this file with your favourite text editor (e.g. `nano` or `vim`). The key `uri` should contain a URI that can be understood by SQLAlchemy (see [here](https://docs.sqlalchemy.org/en/latest/core/engines.html#database-urls) for more information). The default configuration lets the server create an SQLite database in a directory that is system specific.

```bash
# Edit the node's configuration file
vim .config/pytaskmanager/server/default.yaml
```

The configuration file itself contains [yaml](https://yaml.org) and uses _spaces_ for indentation. It should look like this:
```yaml
application:

environments:
  test:
    description: Test
    type: test
    ip: '127.0.0.1' 
    port: 5000  
    api_path: /api
    uri: sqlite:///test.sqlite
    allow_drop_all: True
    logging:
      level:        DEBUG                  # Can be on of 'DEBUG', 'INFO', 'WARNING', 'ERROR', 'CRITICAL'
      file:         test.log.              # Filename of logfile
      use_console:  True                   # Log output to the console?
      backup_count: 5                      # Number of logs to keep
      max_size:     1024                   # Specified in kB (i.e. 1024 means a maximum file size of 1MB)
      format:       "%(asctime)s - %(name)-14s - %(levelname)-8s - %(message)s"
      datefmt:      "%Y-%m-%d %H:%M:%S"

  prod:
    description: Production
    type: prod
    ip: '127.0.0.1' 
    port: 5000  
    api_path: /api
    uri: sqlite:///prod.sqlite
    allow_drop_all: False
    logging:
      level:        DEBUG                  # Can be on of 'DEBUG', 'INFO', 'WARNING', 'ERROR', 'CRITICAL'
      file:         default.log            # Filename of logfile
      use_console:  True                   # Log output to the console?
      backup_count: 5                      # Number of logs to keep
      max_size:     1024                   # Specified in kB (i.e. 1024 means a maximum file size of 1MB)
      format:       "%(asctime)s - %(name)-14s - %(levelname)-8s - %(message)s"
      datefmt:      "%Y-%m-%d %H:%M:%S"
```

## Starting the server
Before starting the server, it is helpful to load a few default organisations, collaborations and users for testing. This can be done by loading the preinstalled fixtures:
```bash
# If needed: activate the Python virtual environment
source ~/venv/ppDLI/bin/activate

# Start the node
ptm server load_fixtures
```

Once the server is configured, the following command can be used to start it:
```bash
# If needed: activate the Python virtual environment
source ~/venv/ppDLI/bin/activate

# Start the node
ptm server start

# Starting ptm without specifying an environment, will use the test environment by default.
# The command above is therefore equivalent to the following:
# ptm server start --environment test
# If you would rather use the production configuration
# ptm server start --environment prod
```

## Troubleshooting
If logging to the console is enabled, starting the server or loading the fixtures should output some information that can be helpful in determining the cause of problems. For example, the output below shows:
* Which environment was used 
* What configuration file was used
* Which database was used (and its location)

```
################################################################################
#                                pytaskmanager                                 #
################################################################################
Started application 'pytaskmanager' with environment 'test'
Current working directory is '/home/melle'
Succesfully loaded configuration from '/home/melle/.config/pytaskmanager/server/default.yaml'
Logging to '/home/melle/.cache/pytaskmanager/log/server/default.log'
Initializing the database
  driver:   sqlite
  host:     None
  port:     None
  database: /home/melle/.local/share/pytaskmanager/server/default/test.sqlite
  username: None
Database initialized!
```

It is also possible to run an iPython shell that has access to the database:
```bash
ptm server shell
```

In the opened shell, one can access the database through the SQLAchemy API defined in [db.py](https://github.com/IKNL/ppDLI/blob/DEV/pytaskmanager/server/db.py):
```python
[u.username for u in db.User.get()] 
# ['admin@small-organization.example',
# 'admin@big-organization.example',
# 'admin@southpark.example',
# 'root']

u = db.User.get(1) 
u.organization.name
# 'Small Organization'
```

Note that this requires the package `iPython` to be installed:
```bash
# If needed: activate the Python virtual environment
source ~/venv/ppDLI/bin/activate

# Install iPython
pip install ipython
```
