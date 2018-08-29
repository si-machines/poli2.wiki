**This is not the procedure for setting up a development machine. That procedure
is located in the hlpr_documentation package's [GitHub wiki](https://github.com/HLP-R/hlpr_documentation/wiki).**

```bash
sudo apt update
sudo apt install -yqq python-catkin-tools
mkdir -p ~/catkin_ws/src
cd ~/catkin_ws/src
git clone https://github.com/si-machines/poli2.git
rosdep update
rosdep install --from-paths . --ignore-src --rosdistro=kinetic -y
wstool init ./ ./poli2/dependencies.rosinstall
sudo apt-get purge ros-kinetic-dynamixel-workbench-toolbox
touch kinova-ros/kinova_moveit_demo/kinova_arm_moveit_demo/CATKIN_IGNORE
catkin build
```
To-do: figure out what packages to use and not use from open-source perspective

## Updating
In the future you can update from all repos using the `wstool update` command.

This pulls all dependencies from the packages `package.xml` files and then uses `wstool` to pull specific forks and branches we depend on.


### Testing installation
You can now try bringing up the system as defined in the [quick start](https://github.com/si-machines/poli2/wiki/Quick-Start#main-components) wiki page.