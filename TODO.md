## Portmaster assist TODO list

_last update_: 4th of December, 2018

The project is mostly finished but I still have some ideas for extra functionality. This page reflects on those ideas in more detail.

### Work in progress

#### Documentation

Right now the documentation is a bit lacking, I'm hoping to fully sort this out. Massive work has already been done on the wiki & the project has also been better tuned (to provide better access to the development history).

#### Faster detection for moved ports

Right now I'm using portmaster.log to detect moved ports, but these changes are also mentioned in /usr/ports/moved. So it might be faster to use this file to check. This also ties into the next issue:

##### Support for deleted ports

Sometimes a port gets deleted, which will be mentioned in portmaster.log, I think that this should also be handled by these scripts somehow. This feature would be related to detection of moved ports.

### Planned feature(s)

#### Support for error handling (vulnerabilities)

Sometimes a port gets marked 'vulnerable' which means that you'll get an error when you're trying to build it. It's possible to overrule this, but that make flag is obviously best used sparsely. The idea is to have P.A. analyze the error log for a possible cause and if it involves vulnerabilities then it should provide an option to (re)build that specific port.

#### Repository support

Many people turn to automated tools to build their own repository, but I actually prefer vanilla tools. As such I also want this project to eventually be able to maintain a full repository.

### Discontinued / rejected ideas

**(better) Jail support**

~~I build most of my ports on my main server itself, but also sporadically using a dedicated jail. This is something I still need to thoroughly test, the feature is beta at best.~~

> This idea was dropped because it should be pretty easy to simply copy these scripts onto the jail and then use them there or from the host itself using _jexec_.
>
> Example: _jexec name_of_jail ~/update/update_

**Merging of pmmove with update**

~~Right now update will stop if it detects mention of moved ports in portmaster.log. It seems more obvious to me if the script itself would handle those.~~

> By default [[pmmove]] will re-install the port using portmaster, but sometimes this is unwanted behavior. Keeping the scripts seperate will allow users to chose for themselves.

