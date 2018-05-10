Portmaster assist is a set of shell scripts which can make it easier to update your ports on FreeBSD while using Portmaster (see ports-mgmt/portmaster in the Ports collection). The project consists of 3 main scripts:

- [[refresh|Refresh-script]]: This updates the ports collection and checks for new versions. Version check is done using both 'portmaster -L' as well as 'pkg version'.
- [[update|Update-script]]: This script performs the actual update of the ports.
- [[pmmove]]: Sometimes ports get moved to a new location within the ports collection, the most recent examples being the KDE4 related ports. This script detects these in the portmaster.log logfile and performs the move. Either by using pkg to rebase the ports origin or by using portmaster to actually re-install the port.

Please note that the project is still work in progress!

_Coming soon_: User manual which explains how to use the project.
