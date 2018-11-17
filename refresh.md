## Overview

_Refresh_ has three main functions:

- Update the Ports collection.
- Generate a list of installed ports for which an update is available.
- Check /usr/ports/UPDATING if there are any special update instructions and save those in a separate file.

If started without any parameters then _refresh_ will perform all actions listed above.

### Generated files

_Refresh_ will generate a series of files within the same directory which should not be manually edited:

- _portmaster.log_: Basically the output of _**portmaster -L**_. It contains a list of all the installed ports and it's used to detect new and moved ports.
- _refresh.log_: This contains a list of all installed ports for which a new version is available.
- _refresh.meta_: Semaphore file which is used to track the time and date since the script was last used.
- _refresh-updating.log_: If there are entries in /usr/ports/UPDATING for any of the installed ports then those will be listed in this file as long as they've been added after the last time the script was used (see also _refresh.meta_).

### Parameters

The following parameters can be used to start _refresh_:

- reset  : Clears refresh-updating.log and performs a full update.
- update : Quickly refreshes the list of newly available ports (refresh.log).
- upfull : Fully refreshes the list of newly available ports (using both Portmaster and pkg).
- clear  : Only empties refresh-updating.log and then exists. Can also be used as a second parameter.
- pkg    : Updates the current package repository ("pkg update"), _this is work in progress_.
- help   : Show a helpscreen.
