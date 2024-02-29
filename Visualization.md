# Running the simulation

A sample of the full-operation command line interface looks like this:

![alt text](https://github.com/newdexterity/Open-Biomanual-Manipulation-System/blob/main/Software/Screenshot%202023-10-12%2015_46_23.png "OperationScreenShot")

We are using `Terminator` for multi-instance terminal setup and here are the basic packages to visualize the robot

## Visualization

Make sure you are on the main computer. For simulation and visualization, you don't need to connect the robot or the ethernet for the raspberry pi.

### From the main computer:
#### Start roscore
```
roscore
```
#### Start visualization and control interfaces for the arms
```
roslaunch moa_description view_arm.launch 
roslaunch moa_bringup moa_bringup.launch 
```
WIP
> add a launch script for slider control here (moa_description)

> add a separate script for virtual toy marker control


### From the main computer: toy mode
Toy mode allows you to control a virtual marker to see how the pose tracking of the robot behaves

```
roslaunch moa_description view_arm.launch 
roslaunch moa_bringup moa_bringup_toy.launch 
```

#### Start servoing nodes for each arm
```
roslaunch moa_servoing moa_left_track_pose.launch 
roslaunch moa_servoing moa_right_track_pose.launch 
```
drag the marker around in rviz and see the robot move!
