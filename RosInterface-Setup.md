You can find the source for RosInterface plugin in the programming/ros_packages folder of your V-REP installatio. The following tutorial walks you through the manual installation of this interface for ROS Kinetic.

## 1. Install the required softwares:
### ROS kinetic:
Follow the instruction on [ROS Kinetic](http://wiki.ros.org/kinetic/Installation) to properly install the desktop-full version of ROS kinetic.
### V-REP
Download the V-REP PRO EDU [http://www.coppeliarobotics.com/downloads.html]
### Some required Ubuntu packages:
    $ sudo apt install git cmake python-tempita python-catkin-tools python-lxml default-jre
### Saxon:
    $ cd ~/Downloads
    $ wget http://downloads.sourceforge.net/project/saxon/Saxon-HE/9.7/SaxonHE9-7-0-8J.zip
    $ cd ~
    $ mkdir -p saxon/bin
    $ cd saxon
    $ unzip ~/Downloads/SaxonHE9-7-0-8J.zip
    $ echo -e '#!/bin/sh\njava -jar "`dirname "$0"`/../saxon9he.jar" "$@"' > bin/saxon
    $ chmod a+x bin/saxon

    # update PATH env var with the location of saxon executable:
    $ echo 'export PATH="$PATH:$HOME/saxon/bin"' >> ~/.bashrc
    $ source ~/.bashrc

## 2. Set the VREP_ROOT variable in ~/.bashrc:
    $ echo 'export VREP_ROOT="$HOME/V-REP_PRO_EDU_V3_4_0_Linux"' >> ~/.bashrc
    # make sure the folder name is same as your installed folder's

## 3. Create a catkin workspace and initialize it:
    $ mkdir -p ~/vrep_ws/src
    $ cd ~/vrep_ws
    $ catkin_init_workspace

## 4. Copy the required plugins
* From the programming/ros_packages folder copy all the folders to vrep_ws/src. 
* Rename the 'v_repExtRosInterface' folder to 'vrep_ros_interface'.

## 5. Install v_repStubsGen:
    $ cd ~/vrep_ws/src/vrep_ros_interface
    $ 


