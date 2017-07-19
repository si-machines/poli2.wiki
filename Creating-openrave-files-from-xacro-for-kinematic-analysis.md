# Creating Openrave files from Xacro or URDF
Openrave has a number of useful tools for kinematic analysis. This details the process of turning ROS standard description files into the file format expected by Openrave.


We will be converting the Kinova Jaco 7dof Xacro file as a demonstration

__Convert xacro to URDF__

`rosrun xacro xacro.py j2s7s300_standalone.xacro > jaco7.xacro.urdf`

__Convert URDF to Collada format__

`rosrun collada_urdf urdf_to_collada jaco7.xacro.urdf jaco7.dae`


__Create a rounded version of the file, otherwise Inverse Kinematic Analysis will not converge__

__X=5 is a good starting point. Increase until precision is acceptable. Decrease if convergence doesn't happen with 5__

`rosrun moveit_ikfast round_collada_numbers.py jaco7.dae jaco7.round.dae 5`


## Openrave Analysis

`openrave --robot=jaco7.rounded.dae --info links`


to get link information. This is necessary for 7dof manipulators since at least one joint will need to be marked as a free joint.

