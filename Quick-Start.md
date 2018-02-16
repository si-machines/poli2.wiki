## Codebase Setup
If you haven't already, create a catkin workspace in the root direction on both __poli1__ and __poli2__. You can see how to do that at http://wiki.ros.org/catkin/Tutorials/create_a_workspace.


Assuming `catkin_ws` is initialized and using a PoliV2 computer.

1. `git clone https://github.com/si-machines/poli2.git` in `src` of catkin_ws
2.  `cd` into root of `catkin_ws`
3.  `rosdep update`
4.  `rosdep install --from-paths src --ignore-src --rosdistro=kinetic -y`
5.  `cd ~/catkin_ws/src` 
6.  `wstool init ./ ./poli2/dependencies.rosinstall`
     - use the forked version of the dynamixel repo (with the correct branch)
     - same with the messages
     - dynamixel repo needs to be fixed to reference the forked one in si-machines 
7.  `sudo apt-get purge ros-kinetic-dynamixel-workbench-toolbox`
     Missing:
     - qt_build
     - ecl_geometry
     - base_local_planner (navigation)
     
     To-do: figure out what packages to use and not use from open-source perspective


In the future you can update from all repos using the `wstool update` command.

This pulls all dependencies from the packages `package.xml` files and then uses `wstool` to pull specific forks and branches we depend on.

## System bringup
### Main components
These files bring up the system critical components including device drivers and exposes them to ROS. Note that some components are connected to specific computers via USB. Consequently, the launchfile that brings up that driver must be run on the PC that the device is connected to. This is noted after the launch file.
1. `roslaunch poli_launch poli1_bringup.launch` - **poli1** - Brings up pillar and vacuum drivers
2. `roslaunch poli_launch poli2_bringup.launch` - **poli2** -Brings up base, arm, navigation stack using existing map for localization
3. `roslaunch poli_launch scan_merger.launch` - **poli2** - Brings up node to merge front/rear laser scans. Must be launched AFTER `poli2_bringup.launch`

### Auxillery components
1. `roslaunch poli_navigation_apps playstation_teleop.launch` - **poli1** - Starts base teleop through a paired playstation controller. Requires that `base_bringup.launch` be up.

### Automating Bringup Procedure
There is a supported method to install launch files as startup services through ROS using the `robot_upstart` package. Much of the work to do the installation has been prepared in the form of scripts.

See `poli_launch/scripts/install_<PC>`. These scripts install the bringup launch files. Note that doing this can cause confusion when multiple user accounts are being used, and that any changes to launch files will require rerunning the installation scripts.

## Navigation
### Making a map
1. Bringup `base_bringup.launch` and `playstation_teleop.launch`.
2. `roslaunch poli_navigation_apps hector_mapping.launch` - This starts the mapping program. You can visualize that you're mapping on the /map topic in RViz. By default, only the front laser scan is used in mapping.
3. Map as much as you'd like.
4. If the map looks good save it: `rosrun map_server map_saver -f my_new_map` - This saves two files: my_new_map.yaml and my_new_map.pgm

If you ever move the **.pgm** and **.yaml** files to a different folder, you must edit the contents of the **.yaml** file with the new location of the **.pgm** file.

## Commanding Elements
Most elements can be commanded through `rostopic echo`. Here we list the topics used to command the different components.
### Pillar
`/pillar/command`.

Units are in meters
### Gripper fingers
`/wsg_50_driver/wsg/goal_position`

Note for this topic, the mode can be left blank, but velocity must be non-zero. Units are in mm. Max range is ~65 mm. Min range is 0mm.
### Pan motor
`/pan_motor/position_controller/command`
### Tilt motor
`/tilt_motor/position_controller/command`