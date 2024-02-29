# Teleoperate the OpenBMP

A sample of the tele-operation command line interface on the main computer looks like this:

![alt text](https://github.com/newdexterity/Open-Biomanual-Manipulation-System/blob/main/Software/Screenshot%202023-10-12%2015_46_23.png "OperationScreenShot")

We are using `Terminator` for multi-instance terminal setup and here are the basic packages to visualize the robot

## Commands

### start roscore on the main computer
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

### start Polhemus
```
roslaunch polhemus_ros_driver start.launch
```
### start serial connections
```
roslaunch polhemus_glove serial_node_both.launch
```

###
###