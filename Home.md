# Table of Contents (Planned chapters...)
* Overview
  * Partlist
  * Raspberry Pi
  * Camera
  * Tracking Software
  * Web Interface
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
  

## Raspbery Pi
You need a Raspberry Pi 3 Module B or Module B+  
If you don't need a long range WiFi connection you can use the Pi right out of the box.  
For debugging reasons you may need a HDMI monitor and an USB keyboard at home. If you plan to use the appliance _as-is_ you just need the camera and an external power supply.  
The Software is running on the Pi 2 but the parameters (resolution, f/s) have to be adapted for a stable run. 
## Camera
You need a picamera V1 or V2. (USB cameras do not work, because the Raspberry has not enough USB bandwidth)  
As I wanted to detect model airplanes in a race I needed a huge field of view (FOV) to cover a full horizontal view. 
... 