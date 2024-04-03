# Teleoperate the OpenBMP
## Hardware initialization

> [!IMPORTANT]  
> Before turning on any power, make sure the joints are spun to their respective initialized starting positions

Make sure the robot joints are in their initial position, then power on the main power supply

Switch on the power for individual Odrive boards and confirm they have completed the boot calibration sequence

If failed, turn off power to the Odrive and reset the initial position

Once all six boards have completed calibration, connect the 6V and 12V power to the hand modules

connect the USB connections for the hand modules

### Setup is complete,

## Wearing the sensors

> [!NOTE]  
> Please make sure the Polhemus and Captoglove sensors are properly configured.




WIP


## Commands to start visualization and sensory system

A sample of the tele-operation command line interface on the main computer looks like this:

![alt text](https://github.com/newdexterity/Open-Biomanual-Manipulation-System/blob/main/Software/Screenshot%202023-10-12%2015_46_23.png "OperationScreenShot")

We are using `Terminator` for multi-instance terminal setup and here are the basic packages to visualize the robot

### Start roscore on the main computer
```
roscore
```
### Start visualization and control interfaces for the arms
```
roslaunch moa_description view_arm.launch 
roslaunch moa_bringup moa_bringup.launch 
```

### Start servoing nodes
```
roslaunch moa_servoing moa_left_track_pose.launch 
roslaunch moa_servoing moa_right_track_pose.launch 
```

### Start Polhemus
```
roslaunch polhemus_ros_driver start.launch
```
### Start Captoglove Docker

```
cd CaptoGloveDocker
./start melodic_11
```

There should be the following text:
```
non-network local connections being added to access control list
Using 'aroa' as username, with UID=1000 and GUID=1000
Mounting host folder '/home/aroa/CaptoGloveDocker/Melodic_11_Projects/' to '/home/aroa/' in the container
Using 'docker' to run container
 * Starting system message bus dbus   [ OK ] 
 * Stopping Bluetooth                 [ OK ] 
 * Starting Bluetooth                 [ OK ]
```
> Instead of `aroa` it should be your computer's username

once the docker has loaded, run:
```
bluetoothctl
scan on
```
Make sure to hold down the button on captoglove until white light appears (about 7 seconds). This puts the captoglove into pairing mode.

Wait for the captoglove and it's MAC address to be found on screen then:

```
scan off
connect MAC_ADDR_OF_YOUR_CAPTOGLOVE
pair
exit
```

The Captoglove should be paired and connected to Bluetooth dbus on the main computer.

To begin transferring glove finger data to ROS, run:

```
roslaunch captoglove_ros_wrapper captoglove_ros_wrapper.launch
```

### Main computer sensory system started
> This should connect all the sensors to allow operation of the virtual robot.


## Commands to start robot connection
> [!CAUTION]
> Real robot will start to move past this point.

### Start serial connections
> [!WARNING]  
> This will transmit and move the hand modules, make sure the glove and sensors are in a relaxed state before proceeding.
```
roslaunch polhemus_glove serial_node_both.launch
```
> Should the serial connection become unreliable, consider having 2 scripts running the nodes separately for fast restart

### Start Odrive connections
> [!WARNING]  
> This will begin data transmission and move the robot arm to the state shown in rViz

> [!NOTE]  
> This requires terminal access to the Raspberry Pi. Could also ssh in.

On a terminal on the raspberry pi, running the following will begin latching the latest published data from ROS and publish the joint positions onto the CAN network.
> [!IMPORTANT] 
> This is for ROS to CAN Passover on the RPi

```
rosrun moa_odrv_ros can_odrive_passover.py 
or
roslaunch moa_odrv_ros odrive_can_ros.launch 
```

> [!TIP]
> To stop teleoperating, use ctrl+c to kill the transfer on the raspberry pi

> [!TIP]
> To stop hand moving, use ctrl+c to stop the serial nodes on the main computer

