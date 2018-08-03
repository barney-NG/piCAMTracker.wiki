# Frequently asked Questions
* [How can I update to the latest version?](#latest-version)
* [Update aborted: I get an error that local changes should be committed before update](#forced-update)

## Login to the Raspberry <a name="login"></a>
Basically there are two different methods to get a shell on the Raspberry.
 * You connect a monitor and a keyboard to the Raspberry. Then follow the [Getting Started](https://projects.raspberrypi.org/en/projects/raspberry-pi-getting-started/6) page.
 * If the Raspberry is connected to your network (WiFi or LAN) you can use a ssh client. (MobaXterm or Putty) Connect to the IP of the Raspberry and login with user _pi_ and password _Olav01_ (if you did't change that default password)
 
## Update to latest version <a name="latest-version"></a>
Currently it is not planned to enable the update via the web interface.  
You need to [login](#login) to the Raspberry and update the software with the following _git_ commands:
```bash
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