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
Units are in meters. Range: 0 to 0.4

Topic: `/pillar/command`

### Pan motor
Units are in radians, approximate range is -1.7 to 1.7.

Topic: `/pan_motor/position_controller/command` 

### Tilt motor
Units are in radians, approximate range is 0 to 1.2.

Topic: `/tilt_motor/position_controller/command`

### Ear LEDs
Ear LEDs are commanded by a lightweight service using enumerated bytes. Check the [message definition](https://github.com/si-machines/poli2/blob/master/poli_msgs/srv/LedEar.srv) command meanings.

    rosservice call /led_ear poli_msgs/LedEar DATA

### Eye LEDs
Similarly to the LedEar service, LedEye has a custom [message generation](https://github.com/si-machines/poli2/blob/master/poli_msgs/srv/LedEye.srv) that is useful to review.

    rosservice call /led_eye poli_msgs/LedEye DATA