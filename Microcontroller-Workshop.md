#Intro#
These notes are intended to be used by an instructor of a short Arduino-based introductory microcontroller course. Topics presented here support the goal of explaining what a microcontroller is, basic C/C++ programming in the Arduino development environment, basic electronic components and how they may interact with a microcontroller. 

***


#Overview#
In this two-hour workshop you will learn all you need to know to begin working with microcontrollers. We will begin by introducing you to the Arduino itself and its development environment. We will compare and contrast the Arduino UNO to the Sparkfun Redboard and the Sparkfun Digital Sandbox. We will point you towards the Arduino website where you will find official Arduino documentation and example code. We will finish by blinking lights and reading sensor values from the Digital Sandbox.

#What is a microcontroller#
A microcontroller is a bare-bones, computer. Its processor, RAM, and [non-volatile memory](https://en.wikipedia.org/wiki/Non-volatile_memory) are all contained on a single chip. Microcontrollers are typically used for controlling and/or sensing things in the physical world. They can be found in many common devices. Microwave ovens, calculators, printers, digital watches, etc. The actual microcontroller in Arduino UNO (blue) and the Sparkfun Digital Sandbox (red), pictured below, is the Atmel ATmega328. We often (and will in this course) refer to the Arduino itself as a microcontroller. The "Arduino" is made up of the ATmega328 microcontroller, and FTDI USB chip, the printed circuit board (PCB), female pin headers, and software called a "bootloader".  Everything on the blue circuit board pictured below except the long rectangular chip aims to make working with the actual microcontroller, the ATmega328, easy. These support features in conjunction with the ATmega328 microcontroller are what we call an Arduino. With that distinction made we will begin to use the terms "microcontroller" and "Arduino" interchangeably.  

[[https://upload.wikimedia.org/wikipedia/commons/thumb/0/0c/ATMEGA328P-PU.jpg/640px-ATMEGA328P-PU.jpg|width=300px]]
[[https://cdn.sparkfun.com//assets/parts/2/7/4/7/09261-1.jpg|width=300px]]

*Atmel ATmega328 in two form factors. Left, dual inline package (DIP). Right, surface mount device (SMD).*

*Images: left, Wikipedia-oomlout CC BY-SA; right, Sparkfun CC BY-NC-SA;*

[[https://cdn.sparkfun.com//assets/parts/6/3/4/3/11021b-00.jpg|width=300px]][[https://cdn.sparkfun.com//assets/parts/9/3/5/0/12651-03.jpg|width=300px]]

*Images: Sparkfun CC BY-NC-SA*


#Programming Language#
Microcontrollers, in general, can be programmed in a variety of languages. Arduinos are programmed in C/C++.  One of the nice things about Arduino is how easy its library makes writing code. No, not that kind of library! In this context, a library contains code that makes writing common functions simple. For example, the Arduino library simplifies outputting a specific voltage to one of its pins, reading a voltage on one of its pins, and displaying text on your computer screen. These library functions can typically do in a line or two of code what it would take several more lines to do without. Language on the [Arduino.cc](https://www.arduino.cc/) website varies regarding what programming language is used to program Arduinos.  Let us clear this up. Arduinos are programmed in C/C++.  They do; however, by default use the Arduino library. -nevertheless you are most definitely writing C/C++ code when you program an Arduino. A detailed write-up on this confusion can be found on the [Hackaday blog](http://hackaday.com/2015/07/28/embed-with-elliot-there-is-no-arduino-language/).

#Interactive Development Environment (IDE)#
The Arduino IDE is software that makes programming the Arduino easy. It features syntax highlighting, a serial monitor, and a window where compile errors are displayed.  It is pretty basic as far as IDEs go, but is appropriate for most programming done with Arduino. It also makes importing example sketches (programs) easy. The list of example programs is extensive. When beginning a program it is often useful to start by browsing the example sketches to see if there is one there to use as a starting place for your own program. 

#Other Microcontrollers#
Don't be led to believe that Arduinos are the be-all and end-all of microcontrollers.  There are countless others each better suited for a specific purpose than others. 
