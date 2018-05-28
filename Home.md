# Table of Contents (Planned chapters...)
* Overview
  * [Partlist](## Partlist Raspberry)
  * [Raspberry Pi](## Raspberry Pi)
  * [Camera](## Camera)
  * [Tracking Software](## Tracking Software)
  * [Web Interface](## Web Interface)
* Physical construction
  * [Case](https://github.com/barney-NG/piCAMTracker/wiki/Coverbox) (Printed Coverbox)
  * Antennas
  * Lenses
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
## Partlist Raspberry
| Pos | Count | Part 
|---|---|--------------------------------
| 1 | 1 | Raspberry Pi 3 B
| 2 | 1 | Cooling Kit (passive) 
| 3 | 1 | PiCamera (Waveshare model 'G' with fisheye lens) 
| 4 | 1 | micro SDHC card (U1 10MB/s)
| 5 | 1 | _HDMI cable (debugging)_
| 6 | 1 | _USB Keyboard (debugging)_
| 7 | 1 | _USB Mouse (debugging)_
| 8 | 1 | _HDMI Monitor (debugging)_

## Partlist Power Supply
| Pos | Count | Part 
|---|---|--------------------------------
| 1 | 3 | Panasonic NCR18650B 3400mAh (or similar) 
| 2 | 1 | StepDown Converter 5V, 2.5A 
| 3 |  | plugs, screws, nuts

We are working on a device which has a power and a wireless low latency switch device intergrated. (Stay tuned)
  

## Raspberry Pi
You need a Raspberry Pi 3 Module B or Module B+  
If you don't need a long range WiFi connection you can use the Pi right out of the box.  
For debugging reasons you may need a HDMI monitor and an USB keyboard at home. If you plan to use the appliance _as-is_ you just need the camera and an external power supply.  
The Software is running on the Pi 2 but the parameters (resolution, f/s) have to be adapted for a stable run. 
## Camera
You need a picamera V1 or V2. (USB cameras do not work, because the Raspberry has not enough USB bandwidth)  
As I wanted to detect model airplanes in a race I needed a huge field of view (FOV) to cover a full horizontal view. 
Today we didn't test very much. The V1 camera with fisheye lens gave the best results so far. With 120° horizontal opening angle you can place the camera very close to the edge.

| Vers | Model | Link 
|---|---|--------------------------------
| V1 | Waveshare Module G with Fisheye 160° FOV | [Module G](https://www.waveshare.com/product/mini-pc/raspberry-pi/cameras/rpi-camera-g.htm?___SID=U)
| V2 | Waveshare Standard V2 camera 73.8° FOV | [Standard V2](https://www.waveshare.com/RPi-Camera-V2.htm)

 
## Tracking Software
The software is designed in modules.

* runtracker: The main module initializes all other modules and runs the main loop
* MotionAnalyzer: Collects moving areas out of the h264 stream
* MotionTracker: Builds objects out of the moving areas and follows them up
* MotionWriter: Once the tracker fires a signal this module converts frames into snapshots and writes them down into the web server area.  

## Web Interface
The web interface has two main purposes:

1. Configure the tracker via your smart phone
2. Show the snapshots of the turns/cuts.

Here are the screenshots of the 3 different web pages.

### Configuration
This page is prepared for future use. Currently just the *Test Crossing Beep* button is working
In future here the user can enable the creation of video dumps for later usage.
[[/images/screen_page1.png|configuration]]  

### Params
On this page you can change the tracking parameters. Until now we were able to track in all situations without changing the parameters.  
TODO: I have to add a vmin parameter which is already in the configuration file may have some usage if there are big waves in the picture.
[[/images/screen_page3.png|params]]  

### Video
I will rename this page to snapshots in the next version.
Here you can see the actual snapshot. In future you should be able to see the last 25 snapshots.
[[/images/screen_page2.png|video]]  
