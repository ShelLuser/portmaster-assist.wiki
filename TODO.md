## Portmaster assist TODO list

This project is mostly finished but I still have some ideas for adding extra functionality. This page reflects on those.

### Work in progress

#### Documentation

Right now the documentation is a bit lacking, I'm hoping to fully sort this out within a few weeks after this update (dated: 11th May 2018).

#### Support for deleted ports

Sometimes a port gets deleted, which will be mentioned in portmaster.log, I think that this should also be handled by these scripts somehow.

### Planned feature(s)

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

