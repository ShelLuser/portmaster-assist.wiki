## About the project

Shortly after I moved from Solaris 10/x86 to FreeBSD I've became quite a fan of the Portmaster project (`ports-mgmt/portmaster`). To me it's the ideal solution which can really make port maintenance a whole lot easier.

However, there are always some other tasks that need to be manually completed. Things like running ~~portsnap~~ `git` to keep your ports collection up to date, checking up with `/usr/ports/UPDATING` to verify that nothing drastic changed (or: if an upgrade requires a special procedure) and of course the handling of any moved ports.

So following the true Unix philosophy I decided to write a script to help me make things easier on myself. The very first script was basically:

```
#!/bin/sh
portmaster -a -x tmux\
	| tee $0.log
```

... where I'd use vim to edit the script & the logfile (`vim -o update update.log`) when an upgrade failed so that I could copy the mentioned portmaster command to continue (minus the port which I'd usually build manually).

Then I added a script to help me sort out the port updates and check `/usr/ports/UPDATING` automatically (`pkg updating` for the win!). Then I shared my setup with a friend who was quite excited about it, and he told me to consider sharing, which I eventually did.

_However..._

### From Subversion to Git

There is a little more to this project than just wanting to share ;)  The main decision to share had little to do with my project but *more* so with Git. I'm not a die-hard developer but more of a sysadmin who also does a fair share of development; this usually boils down to shell scripting and ~~Java~~ Python coding. And I had been using Subversion more frequently ever since I started using FreeBSD, for the simple reason that it was a standard for FreeBSD.

But when I discovered Git I became quite excited because to me Git isn't only a great tool for developers, it can also _seriously_ enhance systems administration tasks as well, ~~check [my blog post](https://shelluser.wordpress.com/2018/05/12/using-git-for-unix-systems-administration/) if you'd like to read more on that~~.

In the mean time I removed my local Subversion repository and replaced that with a very specific collection of Git repositories, one of which is even used throughout my entire server farm.

But I *also* wanted some more hands-on experience with Git, and what better way than trying to maintain a real project on Github? I made plenty of mistakes (the project history is definitely a bit messy) but also learned _a lot_ of good stuff.

#### My (previous!) Git setup

```
   / =====O GitHub
  /      /
P =O==O==O==O Master (main branch)
  \   \    /
   \===O==O Dev (development / experimenting branch)
    \   \
     \===O Stage (testing branch)
```

So my project consisted of 4 branches. Master is what I work with myself; the idea is to ensure that Master _always_ contains a stable ("usable") version. So when I'm working on new features I do so in the 'dev' branch (starting with a merge with the master branch). Usually those get merged right back with master but with some more drastic changes I use 'stage' to test these changes before "releasing".

This whole project gets pushed onto a local server where the backup also takes place.

But to keep my working directory clean from files I don't need (license, readme, etc.) I also maintain a 'github' branch which does contain these files and which upstream is GitHub instead of my LAN server. So whenever I have a new version I 'squash merge' the branch with master, document my changes and then push that onto GitHub.

Although this worked decently well I also learned that it had messy results. Squash merges pick up the entire branch every time you merge, so it's hard to keep track of changes. Therefor I started using another workflow in which I keep the master branch as clean as possible, and fully merge that with the github branch. In order to keep master clean I started using "feature branches" on 'dev' which, if the feature gets implemented, will be "squash merged" into 'dev' and then deleted. The dev branch is then either merged with 'master' for a release or 'stage' to perform more tests after which 'stage' will eventually be used to merge with 'master'. Which in its turn will eventually be merged with 'github' again.

### Summary of some Git mistakes

*Squash merged the wrong branch*

I kept using 'squash merge' to merge 'github' with 'master' but I should have done that on my development branch. So instead of trying to keep 'github' clean I should have actually focussed on keeping 'master' clean(er) and storing the clutter under dev.

*Abused a tag to keep track of merges*

To make sure I knew which features already went into 'github' I started to rely on a _merge_ tag used on the master branch. Not a good idea because it actually made things a lot more complicated than it should have been.

*Not restricting development to the dev branch*

Major development (new features) went onto 'dev' whereas regular changes and smaller ideas were maintained on 'master'. Not a mistake perse but it didn't help to keep 'github' free of clutter and only made the "squash merges" a lot messier.

*"Merging" the wiki submodule into the 'github' branch*

To make wiki maintenance easier on myself I added it as a submodule to my main project. The idea was to make things easier on me, but I accidentally ended up pushing the whole thing back onto GitHub as well. "oops". Very sloppy indeed; if you want to clone the wiki then you can already do so. And because the wiki isn't really useful on the commandline its inclusion served no purpose at all.

### _Thanks for reading!_

Hope you enjoyed reading about this project, if you have questions or problems then you can use the [issue tracker](https://github.com/ShelLuser/portmaster-assist/issues).
