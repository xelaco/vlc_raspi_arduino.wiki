# Welcome to the vlc_raspi_arduino wiki!  

## Sender  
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
> LCD circuit (optional):
> - LCD 16x2  
> - 10 Kohm potentiometer  
> - 220 ohm resistor  
> - wires  
> - breadboard  
 
### Circuit
LED: (+) to pin A0 /// (-) to ground
Resistor : in parallel with the LED
LCD circuit (optional): see Arduino official documentation


_xelaco 2018_