#Intro#
These notes are intended to be used by an instructor of a short Arduino-based introductory microcontroller course. Topics presented here support the goal of explaining what a microcontroller is, basic C/C++ programming in the Arduino development environment, basic electronic components and how they may interact with a microcontroller. 

***


#Overview#
In this two-hour workshop you will learn all you need to know to begin working with microcontrollers. We will begin by introducing you to the Arduino itself and its development environment. We will compare and contrast the Arduino UNO to the Sparkfun Redboard and the Sparkfun Digital Sandbox. We will point you towards the Arduino website where you will find official Arduino documentation and example code. We will finish by blinking lights and reading sensor values from the Digital Sandbox.

#What is a microcontroller#
A microcontroller is a bare-bones, computer. Its processor, RAM, and non-volatile memory are all contained on a single chip. Microcontrollers are typically used for controlling and/or sensing things in the physical world. They can be found in many common devices. Microwaves, calculators, printers, digital watches, etc.

##A note about language and libraries##
No, not that kind of library. In this context, a library contains code that makes writing common functions simple. Arduinos are programmed in the C/C++ programming language. Language on the [Arduino.cc](https://www.arduino.cc/) website varies regarding what programming language is used to program Arduinos.  Let us clear this up. Arduinos are programmed in C/C++.  They do; however, by default use the Arduino library. -nevertheless you are most definitely writing C/C++ code when you program an Arduino. A detailed write-up on this confusion can be found on the [Hackaday blog](http://hackaday.com/2015/07/28/embed-with-elliot-there-is-no-arduino-language/).

[[https://cdn.sparkfun.com//assets/parts/6/3/4/3/11021b-00.jpg|width=200px]][[https://cdn.sparkfun.com//assets/parts/9/3/5/0/12651-03.jpg|width=200px]]

