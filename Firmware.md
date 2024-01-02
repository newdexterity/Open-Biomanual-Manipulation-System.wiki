The OpenBMP utilizes a ROS node on a raspberry pi 4B for converting and relaying latched commands and data from the main ROS system to the CAN network.
The ODrive v3.6 units are daisy chained to the CAN network via the MCP2515 Stand-Alone CAN Controller with SPI Interface. This system is responsible for controlling the 8 DoF upper arms of the robot, from shoulder folding to elbow bending.

The modular arm and hands are controlled via individual ESP32 microcontrollers capable of wireless communication. The current system uses wired connection via the serial USB ports to connect the arms to the main ROS system.


# RPi4 Setup

WIP

# Arm Microcontroller Setup

WIP