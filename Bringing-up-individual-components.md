While the system has been designed to be brought up at once, some components can be brought up individually if desired.
## launch files
`kinova_arm.launch` - Bring up the Jaco2 custom arm and the gripper.

`pillar.launch`, `vacuum_driver.launch` - Both connect rosserial to the arduino based controllers for each component. Changes to the driver must be written and flashed to the microcontroller.

`scan_merger.launch` - for localization purposes, merges front and rear laser scans into a single topic. Must be launched **AFTER** the nodes that publish to `/scan_rear` and `/scan_front`.

`lidar.launch` - brings up nodes to publish `/scan_rear` and `/scan_front`.


## packages
`jaco2_custom_moveit` and `poli2_full_moveit` exist to bringup moveit for the arm + weiss gripper alone, and along with the entire base + chassis, respectively.

