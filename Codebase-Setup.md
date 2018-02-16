## Codebase Setup
If you haven't already, create a catkin workspace in the root direction on both __poli1__ and __poli2__. You can see how to do that at http://wiki.ros.org/catkin/Tutorials/create_a_workspace.


Assuming `catkin_ws` is initialized and using a PoliV2 computer.

1. `git clone https://github.com/si-machines/poli2.git` in `src` of catkin_ws
2.  `cd` into root of `catkin_ws`
3.  `rosdep update`
4.  `rosdep install --from-paths src --ignore-src --rosdistro=kinetic -y`
5.  `cd ~/catkin_ws/src` 
6.  `wstool init ./ ./poli2/dependencies.rosinstall`
7.  `sudo apt-get purge ros-kinetic-dynamixel-workbench-toolbox`
     
     To-do: figure out what packages to use and not use from open-source perspective
8. `roscd kinova_arm_moveit_demo`
9. `touch CATKIN_IGNORE`

In the future you can update from all repos using the `wstool update` command.

This pulls all dependencies from the packages `package.xml` files and then uses `wstool` to pull specific forks and branches we depend on.


### Testing installation
You can now try bringing up the system as defined in the [quick start](https://github.com/si-machines/poli2/wiki/Quick-Start#main-components) wiki page.