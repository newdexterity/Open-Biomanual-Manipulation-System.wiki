# Microcontroller programming for rosserial and servos

The modular arm and hands are controlled via individual ESP32 microcontrollers capable of wireless communication. The current system uses a wired connection via serial USB ports to connect the arms to the central ROS network.

The device is designed to fit different low-level communication protocols for various actuators. We have accommodated standard PWM-driven servos as well as TTL and RS485 communication with the Dynamixel smart actuators.

# Arm Microcontroller Setup

ESP32 dev boards were selected based on cost, available I/O, and potential wireless communication interfaces. Although the CP210x USB to UART chip has been known to cause driver and power issues, we settled on the dev board due to it's profile, availability, and price.

Additionally, the ESP dev boards from Espressif systems can be programmed using different firmware and programming languages. 
The most common being Arduino and Espressif IDF (IoT Development Framework). You can also program these chips with Micropython, Javascript, or even LUA.

We have provided the Arduino code for the ESP32 dev board for control the modular forearm and hand unit at:
> https://github.com/newdexterity/Open-Biomanual-Manipulation-System/tree/main/Software/Arduino_ESP32

## Prerequisites: Arduino IDE Installed
There are plenty of tutorials on how to set up Arduino for programming ESP32.
First, you need to identify what Arduino version you are on, we recommend the legacy version 1.8.19

### Download the Arduino IDE
Goto:
```
https://www.arduino.cc/en/Main/Software
```
Scroll down until you find the Legacy IDE (1.8.x) section
![alt text](https://github.com/newdexterity/Open-Biomanual-Manipulation-System/blob/main/images/readme/arduino-ide.jpg "Arduino IDE Legacy")



WIP