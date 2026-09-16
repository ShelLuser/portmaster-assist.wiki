## Portmaster Assist

This project consists of a set of shell scripts which can make it easier to maintain your ports on FreeBSD while using Portmaster (see `ports-mgmt/portmaster`). The project consists of 3 main scripts:

- [[refresh]]: This script updates the ports collection and checks for new versions for any installed packages. Version check is done using both `portmaster -L` as well as `pkg version -Pol`. In addition it also checks `/usr/ports/CHANGES` for any specifically required update instructions.
- [[update]]: This script upgrades the installed ports for which a new version is available. It can also make use of `~/portmasterfail.txt`.
- *pmmove*: Sometimes ports get moved to a new location within the ports collection ('renamed'). This script detects these changes in the `portmaster.log` logfile and performs the move using Portmaster.

**Note** => `pmmove` is currently marked ***BROKEN***.

### Wiki revision

The whole project is currently being revived and restructured, right now the wiki reflects on the actual *current* situation, while the [issue tracker](https://github.com/ShelLuser/portmaster-assist/issues) contains all currently planned changes & TODO's.
