# Installation Guide

Before reading this page, please make sure :

* Have a computer capable of running Ubuntu 18.04 LTS with sufficient processing and rendering capabilities

* Have installed ROS melodic (we recommend the desktop-full install)

* https://wiki.ros.org/melodic/Installation/Ubuntu

* NOTE: we have not tested the code in later versions of ROS (noetic, ROS2 etc.)

# Main ROS simulation and control environment
> On the main computer (in our case, the NUC) copy the folder into your moah_ws (or catkin_ws)

```
~$ git clone --depth 1 --no-checkout INSERT_REPO_REMOTE_URL
        //root folder of the same name is created
~$ cd INSERT_ROOT_FOLDER_NAME/
~$ git sparse-checkout set INSERT_DESIRED_SUBDIRECTORY_RELATIVE-PATH
        /* the relative path is the path relative to the current -
          - working directory, which should be the cloned root folder above */
~$ git checkout
```
WIP