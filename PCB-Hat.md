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
[[/images/pcb-hat-v2.0.png|PCB]] 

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
|R2             |47k
|R3             |330R
|R4             |4k7
|R5             |330R
|R6             |10k
|R7             |100k
|R8             |330k
|R9             |330R
|R10            |4k7
|R11            |10K
|R12            |10K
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

# Gerber / Design Files
Pls. wait one week