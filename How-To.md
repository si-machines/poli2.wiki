## System bringup
### Main components
These files bring up the system critical components including device drivers and exposes them to ROS. Note that some components are connected to specific computers via USB. Consequently, the launchfile that brings up that driver must be run on the PC that the device is connected to. This is noted after the launch file.
1. `roslaunch poli_launch base_bringup.launch` - **any pc** - Brings up base drivers and ROS system config
2. `roslaunch poli_launch map_navigation.launch` - **any pc** -Brings up navigation stack using existing map for localization
3. `roslaunch poli_launch kinova_arm.launch` - **poli2** - Brings up the custom Jaco2 arm driver and the Weiss gripper driver
4. `roslaunch poli2_full_moveit moveit.launch` - **any pc** - Brings up MoveIt! configuration that is aware of the whole
robot
### Auxillery components
1. `roslaunch poli_navigation_apps playstation_teleop.launch` - **poli1** - Starts base teleop through a paired playstation controller. Requires that `base_bringup.launch` be up.
## Navigation
### Making a map
1. Bringup `base_bringup.launch` and `playstation_teleop.launch`.
2. `roslaunch poli_navigation_apps hector_mapping.launch` - This starts the mapping program. You can visualize that you're mapping on the /map topic in RViz. By default, only the front laser scan is used in mapping.
3. Map as much as you'd like.
4. If the map looks good save it: `rosrun map_server map_saver -f my_new_map` - This saves two files: my_new_map.yaml and my_new_map.pgm

If you ever move the **.pgm** and **.yaml** files to a different folder, you must edit the contents of the **.yaml** file with the new location of the **.pgm** file.