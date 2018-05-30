The following steps assume you have VirtualBox installed. If not, get it from https://www.virtualbox.org/wiki/Downloads.

Download the VM from https://distributedlearning.ai/pytaskmanager.ova and import it into VirtualBox.
The image is prepared with the following credentials:
* root: toor
* ptm: password

The software is installed/configured as follows:
* The PyTaskManager software is installed in `/home/ptm/pytaskmanager`.
* Configuration for the server can be found in `/etc/xdg/pytaskmanager/server/default.yaml`
* The node is configured for the collaboration with id `3` and uses the dataset `/home/ptm/dataset.csv`. The configuration file can be found in `/home/ptm/.config/pytaskmanager/client/default.yaml`.
