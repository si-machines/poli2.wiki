**This is not the procedure for setting up a development machine. That procedure
is located on the [homepage](https://github.com/si-machines/poli2/wiki).**

## Step 1 (all machine types): 
```bash
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu `lsb_release -sc` main" > /etc/apt/sources.list.d/ros-latest.list'
wget http://packages.ros.org/ros.key -O - | sudo apt-key add -
sudo apt update
sudo apt install -yq python-catkin-tools
mkdir -p ~/catkin_ws/src
cd ~/catkin_ws/src
```

## Step 2 (varies based on robot base and whether you're working on machine 1 or machine 2
### Machine 1 on a Segway base (i.e. `moe1`):
```bash
wget https://raw.githubusercontent.com/si-machines/poli2/master/setup/poli2_segway/machine1/poli2_segway_machine1.rosinstall
wstool init ./ poli2_segway_machine1.rosinstall
```
*other configurations coming soon*

## Step 3 (all machine types):
```bash
rosdep update
rosdep install --from-paths . --ignore-src --rosdistro=kinetic -y
sudo apt-get purge ros-kinetic-dynamixel-workbench-toolbox
touch kinova-ros/kinova_moveit_demo/kinova_arm_moveit_demo/CATKIN_IGNORE
catkin build
```

## Updating
In the future you can update from all repos using the `wstool update` command. This essentially runs `git pull` in all the packages listed in the rosinstall file. 


### Testing installation
You can now try bringing up the system as defined in the [quick start](https://github.com/si-machines/poli2/wiki/Quick-Start#main-components) wiki page.