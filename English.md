# Welcome to the vlc_raspi_arduino wiki!  

## Requirements for the sender
> Raspberry Pi  
> Same LED as receiver  
> Wires  
> "wiringpi" library  

##___Circuit___
 * LED: (+) to BCM pin 17 (physical pin 11) /// (-) to ground (physical pin 9, for example)
 * 
 * ___Compilation command___
 * gcc -Wall sender.c -lwiringPi



 * ___Requirements for the receiver___
 * > Arduino
 * > Same LED as sender
 * > Wires
 * > 1 Mohm resistor
 * > LCD circuit (optional) --> LCD 16x2, 10 Kohm potentiometer, 220 ohm resistor, wires, breadboard
 * > This program must be uploaded to an Arduino.
 * 
 * ___Circuit___
 * LED: (+) to pin A0 /// (-) to ground
 * resistor : in parallel with the LED
 * LCD circuit (optional): see Arduino official documentation


_xelaco 2018_