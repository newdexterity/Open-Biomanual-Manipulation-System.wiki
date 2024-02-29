# Visualization

## Running the simulation

Make sure you are on the main computer and have completed the [Installation](https://github.com/newdexterity/Open-Biomanual-Manipulation-System/wiki/Installation) page. You don't need to connect the robot or the ethernet for the raspberry pi for simulation and visualisation.

### From the main computer: rViz Visualization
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

### From the main computer: Slider mode
Slider mode allows you to control the virtual robot via manipulating the joints.

```
roslaunch moa_description view_arm.launch 
roslaunch moa_bringup moa_bringup_toy.launch 
```

### From the main computer: Toy mode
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
