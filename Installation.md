# Installation Guide

Before reading this page, please make sure :

* Have a computer capable of running Ubuntu 18.04 LTS with sufficient processing and rendering capabilities

* Have installed ROS melodic (we recommend the desktop-full install)

* https://wiki.ros.org/melodic/Installation/Ubuntu

* NOTE: we have not tested the code in later versions of ROS (noetic, ROS2, etc.)

# Main ROS simulation and control environment
## Download the source code and packages
> On the main computer (in our case, the NUC) copy the `moah_src` folder into your moah_ws (or catkin_ws) and rename it as `src`

CLI using git
```
mkdir moah_ws
cd moah_ws/
git clone --depth 1 --no-checkout https://github.com/newdexterity/Open-Biomanual-Manipulation-System/
cd Open-Biomanual-Manipulation-System
git sparse-checkout set Software/moah_src/
git checkout
cd Software
mv ~/moah_ws/Open-Biomanual-Manipulation-System/Software/moah_src ~/moah_ws/src
cd ~/moah_ws
sudo rm -rf Open-Biomanual-Manipulation-System
```
in case your git version is too old to support sparse-checkout

> Use the [PPA](https://launchpad.net/%7Egit-core/+archive/ubuntu/ppa) from the maintainers of git on Ubuntu:

```
sudo apt-add-repository ppa:git-core/ppa
sudo apt-get update
sudo apt-get install git
```
Please read [What are PPAs and how do I use them?](https://askubuntu.com/questions/4983/what-are-ppas-and-how-do-i-use-them) if you are unfamiliar with them.

### Alternatively, download the repository
1. Goto https://github.com/newdexterity/Open-Biomanual-Manipulation-System
2. Download the repository as a zip
3. Unzip the file
4. Make a new folder called `moah_ws` under root
5. Navigate to the `moah_src` folder under `Open-Biomanual-Manipulation-System/Software/moah_src`
6. Copy the `moah_src` folder into `moah_ws`
7. Rename the `moah_src` folder as `src`

## Install the package
> This assumes ROS Melodic is fully installed and the user has gone through the basic tutorials on ROS.

In an open terminal, run the following:

```
cd ~/moah_ws
catkin_make
```

This will compile the packages and make them available in the ROS environment. Once the files are compiled, remember to `source devel/setup.bash`

> Alternatively, add the command into .bashrc and save. Remember to close all terminals after this modification
> If there are dependency errors, please install any required packages

## Setup .bashrc for multimachine

Once `catkin_make` has been completed, please close all opened terminals and navigate to your root folder

⋅⋅* This is usually the home folder in the Ubuntu navigation

>Make sure to have `Show Hidden Files` ticked in your Files window. This is the icon on the top right with three lines.
find `.bashrc` and open it with a text editor. Scroll to the bottom and make sure to have the following lines:

```
source /opt/ros/melodic/setup.bash
export ROS_MASTER_URI=http://192.168.1.100:11311/
export ROS_IP=192.168.1.100

#source  ~/catkin_ws/devel/setup.bash
source  ~/moah_ws/devel/setup.bash
```
> Remember to use the `#` sign to comment out other workspaces, such as the `catkin_ws` used in the ROS tutorials

For more information on ROS over multiple machines [Running ROS across multiple machines](https://wiki.ros.org/ROS/Tutorials/MultipleMachines)

## You have installed the packages required for simulating the OpenBMP

* You can run the simulated robot with the installed URDF and robot model
* This allows you to control the forearm modules directly from the main computer via USB, Please check [Electronics](https://github.com/newdexterity/Open-Biomanual-Manipulation-System/wiki/Electronics) page for more details
* Further details on package and launch file functions are WIP
* The basic interfaces for various sensor systems are installed. For running the Bluetooth interface with Captoglove, please follow the [Captoglove Docker](https://github.com/newdexterity/Open-Biomanual-Manipulation-System/wiki/CaptoGlove) page
* For interfacing with the real robot, please follow the [Network](https://github.com/newdexterity/Open-Biomanual-Manipulation-System/wiki/Network) and [Electronics](https://github.com/newdexterity/Open-Biomanual-Manipulation-System/wiki/Electronics) page

> [!TIP]
> You can also setup `odrivetool` on the main computer to debug Odrives via USB connection.

The next step is to set up the [Network](https://github.com/newdexterity/Open-Biomanual-Manipulation-System/wiki/Network) and [Raspberry Pi](https://github.com/newdexterity/Open-Biomanual-Manipulation-System/wiki/InstallingRaspberryPi) for CAN bus communication.

