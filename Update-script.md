## Overview

_Update_ has four main functions:

- Upgrade all ports for which a new version is available.
- Upgrade all ports for which a new version is available, but this time within a jail.
- Continue the upgrade after a previous fail, based on /tmp/portmasterfail.txt.
- Upgrade all installed packages using the package manager ('pkg upgrade').

If started without any parameters then _update_ will start portmaster to update all installed ports.

Please note that the script doesn't support the continue function within a jail yet ('work in progress').

### Generated files

- _update.conf_: If the config file doesn't exist yet then it will be automatically generated with default (commented out) setting(s).
- _update.log_: Contains the output of the upgrade process, this can be used to check the cause for a failed upgrade.

### Parameters

The following parameters can be used:

- jail [name] : Tells _upgrade_ that the build process should be done within a jail. If no name is specified then the first jail within /etc/jail.conf will be used.
- pf : Continue the upgrade based on the entries in /tmp/portmasterfail.txt. This option should only be used after a previous failed upgrade.
- pkg : Upgrade the system using the package manager ('pkg upgrade'). This option is not officially supported as of yet.

