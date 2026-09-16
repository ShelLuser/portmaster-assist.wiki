## Using Portmaster Assist

Portmaster Assist was developed with the idea of making it easier to perform common tasks such as updating the ports collection, checking for new versions of installed ports ('packages') and of course updating those installed ports, all while relying on the Portmaster (`ports-mgmt/portmaster`) script.

Normally this process would require a manual update of the ports collection (`/usr/ports`) using `git`. Then optionally checking which packages are included in the upgrade process (this is probably useful to avoid having to spend hours on waiting for ports like `devel/llvm19` and/or `lang/rust` to build). And finally, of course, you'd perform the upgrade using Portmaster.

~~Normally these tasks would involve ~~portsnap~~ portmaster (or pkg?) and finally portmaster again to perform the actual update(s). With P.A. most of these will only require 2 scripts: _refresh_ and _update_.~~

With *Portmaster Assist* on the other hand you now only need 2 scripts:
- *refresh* => Updates the ports collection and checks all currently installed packages for any updates.
- *update* => Starts the updating process; all updates get build using Portmaster.

### Getting started

Just clone the main repository in a working directory of your chosing. For example, I used to keep mine in ~/updates.

#### refresh

Start the _refresh_ script to begin using Portmaster Assist. This will update your ports collection, generate a meta file (`refresh.meta`) and then generate `portmaster.log` which will list all your installed ports, shows which ones have an update available and which ones were moved. A more brief list of ports for which an update is available can be found in `refresh.log`.

The script also checks `/usr/ports/UPDATING` (using *pkg-updating(8)*) to check if there are specific upgrade instructions for any of the updated port(s). If these are found then they will be stored in `refresh-updating.log`. Keep in mind that if you start _refresh_ for the first it'll list **all** available update instructions for any of the new ports. That's because the meta file was just created; it is used by the script to keep track of the previous date that it was used.

#### update

When refresh is done and there are updated ports available then you can use _update_ to actually install these updates. *Warning*: you can't start _update_ as long as `portmaster.log` is still being generated. That's because this log file is used to check for possibly moved ports.

Be sure to check `update.conf` *before* starting _update_ for the first time because this file contains a list of the port(s) which could be ignored during the update. The default (commented out) list is 'screen' and 'nvidia-driver'. This option can be useful if you want to avoid having to build larger ports every time (`editors/libreoffice` comes to mind) or if an upgrade can interfere with the usage of a program (such as `sysutils/screen`).

After it's started _update_ will show you the output from Portmaster and it also stores this in '_update.log_'.

### When something goes wrong

Sometimes a port fails to build. When that happens then Portmaster will generate a command which you can use to restart the building process, and it'll save this in the file `~/portmasterfail.txt`. _refresh_ can detect the presence of this file and if it finds it it'll ask if you want to use it to continue a previously failed upgrade.

~~If you do then it will store the output for that session in '_update\_failed.log_', this can help you compare error message when something goes wrong again during the re-run.~~

So when an error occurs you only need to fix the error, start _update_ again and it'll continue where you left off if you want it to.. If you answer 'no' (which is the default) then _refresh_ will also ask you if you want to remove `~/portmasterfail.txt`.

##### An example

Let's say a port failed to build because you can only properly build it when it's deinstalled, such as `lang/rust`. You'll notice the error messages in `update.log`, so the proper way to proceed would be to de-install `lang/rust`.

After that you can start _update_ again and it'll ask you if you want to use `~/portmasterfail.txt`. Answer 'y' and the building process continues.

### Clearing _refresh-updating.log_

If there are update instructions for a new port then those will be stored in `refresh-updating.log` after which the scripts won't touch this file anymore. So once you performed the update you'll need to instruct Portmaster Assist to clear it. This can be done by using _refresh_ in two different ways:

* ./refresh reset
  * This will reset the logfile and then continue with updating the ports collection.
* ./refresh clear
  * This will only reset the logfile and then exit.

### Refresh the list of updated ports

Portmaster Assist will only update the list of available updates whenever _refresh_ is ran, but sometimes it can be useful to update this list *without* updating the entire ports collection as well. That's where the '_update_' parameters comes in. Running './refresh update' will only regenerate `refresh.log` by utilizing 'pkg' (so it'll be quickly finished).

If you also want to refresh `portmaster.log` (which will take significantly longer) then you can use: './refresh full'.

### Dealing with moved ports

*This function is currently broken, it'll be revised soon.*

~~If any ports got moved when this will be noticed when running _update_. The script will ask you if you want to run _pmmove_ to handle this. If you answer 'y' then _pmmove_ will be started and it'll use Portmaster to move the ports (so: the new port will get build and the old removed, after which Portmaster will also update any optional dependencies).~~

~~You can also run _pmmove_ manually. This can be useful if you don't want to use Portmaster to (re)build the new port(s) but instead want to use 'pkg' to change their origins only.~~
