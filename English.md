# Welcome to the vlc_raspi_arduino wiki!  
This project is designed to make a Raspberry Pi and an Arduino to communicate by means of two LEDs.  
This is a one-way communication because the two circuits are not the same.  

## Sender  
The sender is a Raspberry Pi with an input device (keyboard, for instance).  
### Requirements for the sender
> Raspberry Pi  
> Same LED as receiver  
> Wires  
> "wiringpi" library  

### Circuit  
LED: (+) to BCM pin 17 (physical pin 11) /// (-) to ground (physical pin 9, for example)

### Compilation command  
`gcc -Wall sender.c -lwiringPi`


## Receiver
### Requirements for the receiver  
> Arduino  
> Same LED as sender  
> Wires  
> 1 Mohm resistor  
> LCD circuit:
> - LCD 16x2  
> - 10 Kohm potentiometer  
> - 220 ohm resistor  
> - wires  
> - breadboard  
 
### Circuit
LED: (+) to pin A0 /// (-) to ground  
Resistor : in parallel with the LED  
LCD circuit: see Arduino official documentation to have a diagram

_xelaco 2018_