Portmaster assist is a set of shell scripts which can make it easier to update your ports on FreeBSD while using Portmaster (see ports-mgmt/portmaster in the Ports collection). The project consists of 3 main scripts:

- [[refresh|Refresh-script]]: This updates the ports collection and checks for new versions. Version check is done using both 'portmaster -L' as well as 'pkg version'.
- [[pmmove]]: Sometimes ports get moved to a new location within the ports collection, the most recent examples being the KDE4 related ports. This script detects these in the portmaster.log logfile and performs the move. Either by using pkg to rebase the ports origin or by using portmaster to actually re-install the port.
- [[update|Update-script]]: This script performs the actual update of the ports.

Please note: the whole project is work in progress!

At the time of writing these scripts cannot be used "out of the box" (after cloning), but that will soon be fixed.
