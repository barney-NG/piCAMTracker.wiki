# Printed Circuit Board
The PCB is designed to fit as hat on the Raspberry Pi. It shall cover the following functionalities:

* Provide a 5V power supply
* Battery connection
* Shutdown switch
* Battery protection
* Buzzer
* Power and Status LED 
* wireless connection/switch (XBee based)

## Pinout v2.0  
[[/images/pinout-v2.0.png|Pinout]] 

## Layout v2.0 
The PDF: [Circuit diagram of pcb hat v2.0](https://drive.google.com/open?id=17szz62GJ1yxAps_2BAedj7ZJB9MdI-gK)
[[/images/pcb-hat-v2.0.png|PCB]] 

### Amendments from Simon on V2.0
We had some unexpected shutdowns on some Raspberry boards with the actual design.  
(see section [Gerber/Design Files](#gerber))

I've had a look at updating the design to include the two additional capacitors, but it means some redesign of the PCB layout - which I don't currently have time for.  The easy solution is to use the existing design and simply solder the extra capacitors on.  With the capacitors in place there are no unexpected shutdowns occurring.

So attached is the zip file for manufacturing.  It contains the gerber and drill files.  Also attached is the circuit diagram. Note that the circuit diagram has one small name error.  The RPi GPIO header has two pins labeled as GPIO17.  The bottom one should be GPIO27.  It makes no difference to the circuit design.

If you want to get some PCBs made then you should specify 2 oz copper tracks (70 micro?) .  This ensures that the power tracks are capable of carrying up to 2A current that the RPi power supply should be rated to - although it seems to only draw around 200mA.

Two 0.1uF capacitors should be soldered:
- one between GND and EN on the D24V22F5
- one across the collector and emitter pins of transistor Q2

I have not installed R2.  This is part of the low battery voltage detection.  I've decided that it is not stable or accurate enough - so better to not have it.  The actual battery voltage can be obtained from the xbee - either by the RPi or remotely from my timing system.

Cheers
Simon

## Partlist v2.0
|Reference      |Value
|---------------|---------------------------------------------------------------
|B1             |Battery connector
|C1             |330uF (not on prototype PCB but is required - mount on back of PCB direct to xbee pins)
|C2             |4.7uF
|D1             |1N5401 (not on prototype)
|Q1             |BC548 or similar NPN
|Q2             |BC548 or similar NPN
|Q3             |BC548 or similar NPN
|R1             |100k
|R2             |47k (don't use it in this version!)
|R3             |330R
|R4             |4k7
|R5             |330R
|R6             |10k
|R7             |1k
|R8             |330k
|R9             |330R
|R10            |4k7
|R11            |10K
|R12            |10K
|R13            |470K
|R14            |47K
|S1             |Power switch connector
|U1             |D24V22F (Pololu step down converter)
|U2             |SIP 3 vertical header
|U3             |XBEE
|U4             |SIP7 right angle header
|U5             |Assoc LED
|U6             |RPi GPIO
|U7             |Reserved LED
|U8             |Status LED
|U9             |Piezo buzzer

# Gerber / Design Files <a name="gerber"></a>
[drill and gerber files v2.0](https://drive.google.com/open?id=1hIMkmiTf2RhH3ElXaB26WHme3B0sj4pw)