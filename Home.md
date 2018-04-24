# Table of Contents (Planned chapters...)
* Overview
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
## Raspbery Pi
You need a Raspberry Pi 3 Module B or Module B+  
If you don't need a long range WiFi connection you can use the Pi right out of the box.  
For debugging reasons you may need a HDMI monitor and an USB keyboard at home. If you plan to use the appliance _as-is_ you just need the camera and an external power supply.  
The Software is running on the Pi 2 but the parameters (resolution, f/s) have to be adapted for a stable run. 
## Camera
You need a picamera V1 or V2. (USB cameras do not work, because the Raspberry has not enough USB bandwidth)  
As I wanted to detect model airplanes in a race I needed a huge field of view (FOV) to cover a full horizontal view. 
... 