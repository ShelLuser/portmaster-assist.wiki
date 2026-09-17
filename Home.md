## Portmaster Assist

This project consists of a set of shell scripts which can make it easier to maintain your ports on FreeBSD with Portmaster (see `ports-mgmt/portmaster`). The project consists of 3 main scripts:

- [[refresh]]: This script updates the ports collection and checks for new versions for any installed packages. Version check is done using both `portmaster -L` as well as `pkg version -Pol`. In addition it also checks `/usr/ports/CHANGES` for any required update instructions.
- [[update]]: This script upgrades the installed ports for which a new version is available, assuing that these weren't added to the ignore list in the config file. It can also make use of `~/portmasterfail.txt` to continue a previously failed build process.
- *pmmove*: Sometimes ports get moved to a new location within the ports collection ('renamed'). This script detects these changes in the `portmaster.log` logfile and performs the move using Portmaster.

**Note** => `pmmove` is currently marked ***BROKEN*** (more info [here](https://github.com/ShelLuser/portmaster-assist/issues/6)).

### AI Disclaimer

I'm relying on Copilot to help me with generic tasks, such as converting a README markup file into a plaintext file so that it's better readable on consoles (like a FreeBSD commandline?). Or to help me better understand specific issues, such as error codes from the ShellCheck VS Code extension.

What I'm ***not*** doing is to make it do my work for me. So in order to provide full disclosure I've included all the prompts which I'm actively using to instruct GitHub Copilot, the first one being `write-disclaimer.md` in which I tasked it with generating [[my official AI usage disclaimer|DISCLAIMER]].

### Wiki revision

The whole project is currently being revived and restructured, right now the wiki reflects on the actual *current* situation, while the [issue tracker](https://github.com/ShelLuser/portmaster-assist/issues) contains all currently planned changes & TODO's.
