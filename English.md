# Welcome to the vlc_raspi_arduino wiki!  
This project is designed to make a Raspberry Pi and an Arduino communicate by means of two identical LEDs.  
A LED can make light, however, it can also act as a photoresistor, but it can only receive light of the color it can produce. So the LEDs must be strictly identical. It is interesting because you do not need to add a filter to prevent other lights to influence the signal.  
This is a one-way communication because the two circuits are not the same. 

<img src="https://github.com/xelaco/vlc_raspi_arduino/blob/master/img/20181203_134115.jpg" alt="Big picture" width="800"/>
![Big picture](https://github.com/xelaco/vlc_raspi_arduino/blob/master/img/20181203_134115.jpg)   

## Sender  
The sender is a Raspberry Pi with an input device (keyboard, for instance).  

### Requirements for the sender
> Raspberry Pi  
> Same LED as receiver  
> Wires  
> "wiringpi" library (go to wiringpi.com if the program cannot be compiled)  

### Circuit  
LED: (+) to BCM pin 17 (physical pin 11) /// (-) to ground (physical pin 9, for example)  

![Raspberry Pi GPIO](https://github.com/xelaco/vlc_raspi_arduino/blob/master/img/20181203_130659.jpg) 

### Compilation command  
`gcc -Wall sender.c -lwiringPi`


## Receiver
The receiver is a Arduino with a LCD (16x2 pixels).  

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

![Arduino circuit](https://github.com/xelaco/vlc_raspi_arduino/blob/master/img/20181203_130715.jpg) 

## LEDs
The LEDs must be very near (it should be possible to increase distance using more powerful LEDs) and aligned.

![LEDs  photos](https://github.com/xelaco/vlc_raspi_arduino/blob/master/img/20181203_130737.jpg) 

_xelaco 2018_