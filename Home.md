# Welcome to the vrep_teleop wiki!
## Using vrep_teleop:
For running this project you need to install V-REP and setup its RosInterface plugin. Follow this [guide](https://github.com/akhilj95/vrep_teleop/wiki/RosInterface-Setup) for the setup.

Download and extract this project in the same catkin workspace as used for the RosInterface. Open _meta/messages.txt_ of vrep_ros_interface package and add 

    vrep_teleop/Joints

In _CMakeLists.txt_ of vrep_ros_interface package add 'vrep_teleop' to the list of package names in catkin_package(). Open _package.xml_, and add these two lines:

    <build_depend>vrep_teleop</build_depend>
    <run_depend>vrep_teleop</run_depend>

Rebuild your catkin workspace and copy the library file _libv_repExtRosInterface.so_ in _devel/lib_ folder to your V-REP installation folder.