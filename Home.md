# Donate

If you like this project you can donate and I can buy and test new equipment for the piCAMTracker. 

[![paypal](https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif)](https://paypal.me/abarnitzke)

# Table of Contents (Under construction...)
* Overview
  * [Partlist](#partlist)
  * [Raspberry Pi](#raspberrypi)
  * [Howto setup the Raspberry](#setup)
  * [Camera](#camera)
  * [Tracking Software](#TrackingSoftware)
  * [Configuration File](#configJason)
  * [Web Interface](#WebInterface)
  * [Wifi Hotspot](#HotSpot)
* Physical construction
  * [Case](https://github.com/barney-NG/piCAMTracker/wiki/Coverbox) (Printed Coverbox)
  * [PCB Hat](https://github.com/barney-NG/piCAMTracker/wiki/PCB-Hat)
  * [Antennas](#antennas)
  * [Lenses](#lenses)
* Electrical construction
  * Power On/Off
  * Power Supply
  * Wireless Signal Transmission 
* Software
  * Overview
    * Background Separation
    * Object Detection
    * Object Tracking
    * Limits
  * Modules

# Overview
Once the camera detects a crossing object a 200ms positive signal is emitted on GPIO 17. (greenLED in the config file)


## Partlist-Raspberry <a name="partlist"></a>
| Pos | Count | Part 
|---|---|--------------------------------
| 1 | 1 | Raspberry Pi 4 B 1GB or more (or 3 or 3 B+)
| 2 | 1 | Cooling Kit (passive) 
| 3 | 1 | PiCamera (See [Camera](#camera) Section) 
| 4 | 1 | micro SDHC card (U1 10MB/s)
| 5 | 1 | _HDMI cable (debugging)_
| 6 | 1 | _USB Keyboard (debugging)_
| 7 | 1 | _USB Mouse (debugging)_
| 8 | 1 | _HDMI Monitor (debugging)_

## Partlist-Power-Supply
| Pos | Count | Part 
|---|---|--------------------------------
| 1 | 3 | Panasonic NCR18650B 3400mAh (or similar) 
| 2 | 1 | StepDown Converter 5V, 2.5A [Pololu 5V converter](https://www.pololu.com/product/2850)
| 3 | 1 | Power On/Off switch 
| 4 |  | plugs, screws, nuts

We are working on a device which has a power and a wireless low latency switch device integrated. (contact Simon Watts pls)
  

## Raspberry-Pi <a name="raspberrypi"></a>
You need a Raspberry [Pi 4 Module B](https://www.raspberrypi.org/products/raspberry-pi-4-model-b/) (The 1GB version will do.)
If you don't need a long range WiFi connection you can use the Pi right out of the box.  
For debugging reasons you may need a HDMI monitor and an USB keyboard at home. If you plan to use the appliance _as-is_ you just need the camera and an external power supply. You cannot reuse the external power from your Pi 3 and you also need to buy a Micro HDMI to HDMI adapter. 
The Software is still running on the [Pi 3 Module B+](https://www.raspberrypi.org/products/raspberry-pi-3-model-b-plus/) and even on the Pi 3. You have to make sure you are using at least the v0.6 image on this nodes.


### Howto Setup the Raspberry <a name="setup"></a>
If you want to know what the Raspberry is I recommend to peek a little bit in the Raspberry [help pages](https://www.raspberrypi.org/help/)

#### Creating the SD card
First you need to download the v0.7.1 as zipped image from [here](https://drive.google.com/file/d/1yGv1e2WhfLpvkmNaKgaGtbny8oViM-Pk/view?usp=sharing). Then follow up the instructions given in the [Installation Guide](https://www.raspberrypi.org/documentation/installation/installing-images/README.md)

#### Set the WiFi Country and connect to your WiFi router
If you don't plan to use the [Web Interface](#WebInterface) you don't need to setup anything special.
Because I build the image here in Germany the WiFi area needs to be adapted.
The most easiest way to do this is via the graphical interface of the Raspberry.
Connect the HDMI monitor, the USB mouse and an USB keyboard to the Raspberry and power it on.
Then follow the instructions given in the [Getting Started](https://projects.raspberrypi.org/en/projects/raspberry-pi-getting-started/6) section of the Raspberry help pages.
**Attention**: If you have enabled the Wifi hotspot (see [hotspot](#HotSpot) section) you have to disable it on your device before you can change the Wifi settings.

### Set the Keyboard
Because I build the image here in Germany the Keyboard needs to be adapted too. (It is a nice lesson to guess where all the characters are hidden on the German keyboard :)
In the previous chapter you followed the instructions given in the [Getting Started](https://projects.raspberrypi.org/en/projects/raspberry-pi-getting-started/6) section of the Raspberry help pages.
In the same _Localization_ tab you can setup your keyboard also. Stay with the 105-key model. Just change the layout according your country.  

#### Set Computer Name
You don't need to change the name. If you payed attention I am quite sure you mentioned at which tab of the _Raspberry Pi Configuration_ dialogue you are able to change the computer's name. (I leave that as a lesson for you.)
 
## Camera
You need a picamera V1 or V2. (USB cameras do not work, because the Raspberry has not enough USB bandwidth)  
As I wanted to detect model airplanes in a race I needed a huge field of view (FOV) to cover a full horizontal view. 
For F3F the V1 camera with fisheye lens gave the best results so far. With 120° horizontal opening angle you can place the camera quite close to the edge. We have the first promising results from F3B testing with the V2 camera.

| Vers | Model | Link 
|---|---|--------------------------------
| V1 | Waveshare Module G with Fisheye 160° FOV | [Module G](https://www.waveshare.com/product/mini-pc/raspberry-pi/cameras/rpi-camera-g.htm?___SID=U)
| V2 | Waveshare Standard V2 camera 73.8° FOV | [Standard V2](https://www.waveshare.com/RPi-Camera-V2.htm)

## Tracking-Software <a name="TrackingSoftware"></a>
The software is designed in modules.

* runtracker: The main module initializes all other modules and runs the main loop
* MotionAnalyzer: Collects moving areas out of the h264 stream
* MotionTracker: Builds objects out of the moving areas and follows them up
* MotionWriter: Once the tracker fires a signal this module converts frames into snapshots and writes them down into the web server area.

## Configuration File <a name="configJason"></a>
The configuration file should hold all parameters which may be configured in the software. Some can be changed via the web interface and others are just there because they may be changed in future.

| Name         | Default Value | Comment 
|--------------|---|--------------
|baseB| "(none\|left\|right)"| left\/right: only planes from the right/left site are detected 
|cmdFIFO| "path" | (internal) pointer to web interface
|debug| false | currently disabled
|debugInputPort| 2 | a switch connected to GPIO2 enables debugging
|exposure| 0 | exposure correction use -10..0 running against the sun and 0..10 if you have difficulties with a dark backround
|fastMode| false | enables the camera to run as fast as possible (V1: 640x480@90fps, V2: 928x704@90fps)
|greenLEDPort| 17 | the GPIO port for the *"turn"* signal
|ledActiveLow| false | if you need the signal active low set this value to true
|maxArea| 5000 | objects bigger this area are ignored
|maxDist| 6 | number of blocks an object may move from one frame to another
|maxSnapshots| 100 | number of snapshots stored on file system
|maxTracks| 16 | (internal) maximal number of tracked objects
|minArea| 1 | objects smaller that this are ignored
|minCosDelta| 0.5 | (internal) objects are allowed to differ in angle+/- 60° 
|minDist| 0 | objects must advance a least this number of blocks
|offsetX| 0 | (internal) x offset of the debug window
|offsetY| 0 | (internal) y offset of the debug window
|preview| true | (internal) enable preview
|previewH| 480 | (internal) height of preview window
|previewR| 0 | (internal) unused
|previewW| 640 | (internal) width of preview
|previewX| 50 | (internal) x offset of preview 
|previewY| 80 | (internal) y offset of preview
|quitAppByGPIO| false | (internal) unused
|redLEDPort| 27 | GPIO port of *"cut"* signal
|sadThreshold| 180 | minimum absolute difference of a block between two frames
|serialPort| "/dev/serial0" | (internal) serial port name
|serialConf| "9600 8N1" | (internal) serial setup
|signalLength| 300.0 | signal lenght of *turn/cut* signal in ms
|statusLEDPort| 23 | An LED on this GPIO port is switched on with application start
|trackLifeTime| 5 | number of frames a track can be alive
|trackMaturity| 5 | number of frames a track must be valid before it can raise a *turn/cut* signal
|vMax| 15 | objects faste than this are ignored
|vMin| 1 | objects slower than this are ignored
|videoLength| 30 | length of video (stay below 60 -- otherwise memory will be exhausted)
|viewAngle| 270 | camera position (0, 90, 180, 270)
|xCross| -1 | generate turn signal at this x position
|yCross| 30 | generate turn signal at this y position


## Web-Interface <a name="WebInterface"></a>
The web interface has two main purposes:

1. Configure the tracker via your smart phone
2. Show the snapshots of the turns/cuts.

Here are the screenshots of the 3 different web pages.

### Params <a name="guiparams"></a>
On this page you can change the tracking parameters. Until now we were able to track in all situations without changing the parameters.  
[[/images/screen_page3.png|params]]  

* *Minimum Speed:* [Moving blocks](https://en.wikipedia.org/wiki/Macroblock) with less than this value are are ignored. Raising this value may help removing small moving areas. (Next step is to test if we can omit moving waves by changing this value)
* *Maximum Speed:* [Moving blocks](https://en.wikipedia.org/wiki/Macroblock) with more than this value are are ignored. Very fast moving areas may be blocked out like low crossing bees and bugs.
* *Noise Level:* How much difference [SAD](https://en.wikipedia.org/wiki/Sum_of_absolute_differences) between two frames. Default 180: Use all information. This value is working on input side. Lower values give more sensitivity. Higher values reduce noise.
* *Minimum Area:* Objects with less this area will be ignored. The unit is a [moving block](https://en.wikipedia.org/wiki/Macroblock) 16x16 pixels. A [moving block](https://en.wikipedia.org/wiki/Macroblock) is an object with a couple of properties generated by GPU of the Raspberry Pi.
* *Maximum Area:* Objects bigger than this area are ignored. (To avoid CPU overload there is an internal maximum that rejects frames with more than 25% change -- typically raised when eager testers wave their hand directly in front of the camera :)
* *Maximum Motion Distance:* At the beginning you must decide how far away the algorithm may search for moving objects. The bigger this value is the faster the objects may be. If you choose big values here the error rate raises because moving parts may be joined which are not related. Once an object has been stabilized it knows for itself how it is moving. The unit is again one moving block. (16x16 pixels) 
* *Detection Maturity:* This is the number of positives an object must have before it is mature enough to raise a turn signal. If there are very fast objects to be recognized this number needs to be lower. Higher numbers may ensure better detection results. The absolute minimum is 4 and the absolute maximum should be less than the crossing value.   
* *Object Extension:* When objects are nearby crossing the camera sees more and more details. This option enables the tracker to collect different neighbored objects into one bigger object. Doing this it observes an extended rectangle around each detected object. The amount of the extension is given in this parameter.
* *Exposure Compensation:* When you are running against the sun, giving this parameter a negative value may enable the camera to detect objects even if they are directly in front of the sun the whole picture becomes darker. Giving this parameter a posive value enlightens the shadows in the picture. So it may be possible to detect objects in areas where you have a dark background and the camera has difficulties to detect dark undersides. Atention: This option can not be used if there is not enough light available! (The frame rate will become smaller -- the camera cannot produce light for you)  
* *fast Mode:* fast mode tries to get as much frames per second out of the camera as possible. If set in `config.json` the camera starts in fast mode by default. If not set in `config.json` it is possible to switch to fast mode via the web interface.

### Snapshots <a name="guivideo"></a>
Here you can see the actual snapshot. In future you should be able to see the last 25 snapshots.
[[/images/screen_page2.png|video]]  

### Configuration <a name="guiconfiguration"></a>
This page is prepared for future use. Currently just the *Test Crossing Beep* button is working
In future here the user can enable the creation of video dumps for later usage.
[[/images/screen_page1.png|configuration]]  

### WiFi Hotspot <a name="HotSpot"></a>
If you want to connect to the web interface outdoors it is the most convenient approach that each Tracker creates its own hotspot. The Tracker is prepared to run the hotspot in parallel to a configured wifi connection.
#### Setup/Enable the hotspot
1. open terminal. (klick the terminal symbol on the right pane)
1. edit the config.json file
```
geany piCAMTracker/config.json
```
1. change the line _"accessPoint": false,_ to _"accessPoint": true,_
1. change the line _"ssid": "NO",_ to _"ssid": "LEFT",_ or _"ssid": "RIGHT",_ or whatever name is convenient for you. (must have more than 2 characters)
1. save the file. (File->Save)
1. quit editor. (File->Quit)
1. reboot the device with:
```
sudo reboot
``` 
now the new network name should be visible in your network list.
The preconfigured password is: _Olav0101_
Be aware that your existing Wifi connection still works as expected but you are not able to scan for new connections with wifi symbol in the right panel. (lxpanel: dhcpcd-ui)

You can print and stick the qrcode to your camera. Here are the ones for _LEFT_ and _RIGHT_.

LEFT: [[/images/LEFT-qrcode.png|LEFT]] RIGHT: [[/images/RIGHT-qrcode.png|RIGHT]] 

You can generate your own code on [qifi.org](https://qifi.org/) for example.

#### Disable the hotspot
You need to connect to your device with keyboard and screen.
1. open terminal. (klick the terminal symbol on the right pane)
1. edit the config.json file
```
geany piCAMTracker/config.json
```
1. change the line _"accessPoint": true,_ to _"accessPoint": false,_
1. save the file. (File->Save)
1. quit editor. (File->Quit)
1. reboot the device with:
```
sudo reboot
``` 

## Physical Construction
### Case
see [Case](https://github.com/barney-NG/piCAMTracker/wiki/Coverbox) (Printed Coverbox)

### Antennas <a name="antennas"></a>
There are two openings for antennas in the cover. One for the wireless switch and the other for an external WiFi antenna.
Currently you cannot connect an USB WiFi interface because the cover is too small :-/
I am using a Rpi4 with pre-installed UF-L plug. [reference](https://geeks-r-us.de/produkt/raspberry-pi-4-mit-u-fl-buchse/) (German).
50 meters is no problem with a 5dBi antenna.

### Lenses <a name="lenses"></a>
The opening of the cover has a diameter of 46mm. All standard UV filters should fit.
The filter is not needed for detection. It is just something to close the cover and protect the camera lens.
Currently I make some tests with ND filters (ND4 or ND8) to enable the camera working directly against the sun.
