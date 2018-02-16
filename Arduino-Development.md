# Arduinos as controllers
Arduinos are used in the Poli2 platform for control of LEDs and to drive the telescoping pillar. Especially for the LEDs, you may want to add additional features to the existing ROS interface. To do this, you'll need to edit the arduino file and re-flash to the correct arduino. 

This page walks through setting up the Arduino IDE to be able to compile and flash to an arduino.

## Setting up the IDE
First you need the official Arduino IDE. Download and install from the Arduino [website](https://www.arduino.cc/en/Main/Software).

Next, install `rosserial` packages. If you've already setup the `Poli2` codebase, these packages should already be installed. 

If not, install with:

    sudo apt-get install ros-$ROS_DISTRO-rosserial-arduino
    sudo apt-get install ros-$ROS_DISTRO-rosserial

### Required libraries 
Next you'll need to download the required libraries.
`cd ~/sketchbook/libraries/` and clone the following repositories

- Adafruit Circuit Playground - https://github.com/adafruit/Adafruit_CircuitPlayground.git
- Adafruit DotStar - https://github.com/adafruit/Adafruit_DotStar.git
- Adafruit Dotstar Matrix - https://github.com/adafruit/Adafruit_DotStarMatrix.git
- Adafruit GFX - https://github.com/adafruit/Adafruit-GFX-Library.git
- apa102 - https://github.com/pololu/apa102-arduino.git
- FastGPIO_2 - https://github.com/pololu/fastgpio-arduino.git
- DualMC33926MotorShield - https://github.com/pololu/dual-mc33926-motor-shield.git

Once these have all been cloned, rename any folders that have dashes instead of underscores. This is annoying, but required for the Arduino IDE. 

For example, cloning `Adafruit-DotStarMatrix.git` creates a folder `Adafruit-DocStarMatrix` which must be changed to `Adafruit_DotStarMatrix`. Do this for all libraries installed.

Finally, you need to generate `ros_lib`. Before running this, you **NEED** to have the `Poli2` codebase installed and compiled.

Still in the `~/sketchbook/libraries` folder, run

    rosrun rosserial_arduino make_libraries.py .

which generates base ROS messages and libraries, but also any custom messages that exist on your system.

Check the [ros wiki page](http://wiki.ros.org/rosserial_arduino/Tutorials/Arduino%20IDE%20Setup) for setting up the IDE if you encounter issues.

## Editing and flashing files
You can now edit the files that exist in the `poli_launch/scripts/arduino` directory of the repository through the Arduino IDE. You should be able to compile and flash to `Poli2` arduinos. Flashing is done through the IDE and must happen when the arduino is NOT being run on ROS- ie the robot should not be brought up through launch files.

**NOTE**: it IS important to flash the file to the correct file to the correct arduino (identified by its device name on the computer) and selecting the correct board.

At the time of writing:
- LED + limit switch arduino - /dev/ttyACM0 - poli1 - ArduinoMega 2560 
- Pillar - /dev/ttyACM1 - poli1 - ArduinoUno
- Vacuum Gripper - /dev/ttyACM2 - poli1 - ArduinoUno
- Sonar - /dev/ttyUSB0 - poli1 - ArduinoTeensy?