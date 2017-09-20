## Bringup the arm
As of PR #15, the arm and the gripper can be brought up in the same file, `kinova_arm.launch` in the `poli_launch` package.

### A note about the gripper
The gripper connects to the arm physically through a mount, but communicates with ROS wirelessly through the network that is brought up with the robot. While the gripper can be brought on either Poli1 or Poli2, it must be brought up into `auto_update` com_mode. 

### A note about the arm
The arm is not yet network-capable and connects through USB to a particular computer. As such the arm driver must be brought up on the computer that the arm is connected to.