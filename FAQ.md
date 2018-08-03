# Frequently asked Questions
* [How can I update to the latest version?](#latest-version)
* [Update aborted: I get an error that local changes should be committed before update](#forced-update)

## Update to latest version <a name="latest-version"></a>
Currently it is not planned to enable the update via the web interface.  
You need to [login](#login) to the Raspberry and update the software with the following _git_ commands:
```
cd piCAMTracker
git pull
``` 

## Forced update to latest version <a name="forced-update"></a>
if you get an error that your local changes conflict with the origin you need to force the update and redo your local changes. (Experienced people can do a ```git stash``` and merge their changes afterwards.
The following commands will remove all changes and update your local files to the latest version on the server:
```bash
cd piCAMTracker
git fetch --all
git reset --hard origin/master
git pull origin master
``` 
Now you have to adapt your latest changes again.  
This will be mostly:  
* yCross: 28
* viewAngle: 90  
for the V2 cameras