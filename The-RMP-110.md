# Launching the RMP
Currently, the RMP driver does not accept velocity or higher level navigation goals without the RMP version of movebase running. Thus some form of navigation must always be on in order to communicate with the base bidirectionally.

First bring up the driver:

`roslaunch poli_launch rmp_base.launch`

Then bring up the interface that will allow commands to be processed:

`roslaunch poli_launch poli_navigation.launch`


## Teleoperation

Ensure the playstation controller driver is running:

`sixadd --start`

then, in a separate terminal, 

`roslaunch poli_navigation_launch playstation_teleop.launch`
***

# Configuring your computer for RMP
The RMP driver is setup such that all configuration is stored in the environment. This requires sourcing the `poli_RMP.bash` file which has the correct configuration.

## Configuring ethernet
_note: this is pre-router and thus pre-bridged connection(s) configuration_

Add this to `/etc/network/interfaces`
```
auto eth1
iface eth1 inet static
address 10.66.171.4
netmask 255.255.255.0
```

***

# References:
[RMP wiki](https://github.com/StanleyInnovation/segway_v3_robot)

[RMP manual](https://stanleyinnovation.com/wp-content/uploads/2014/09/RMP-440-LE-V3-Manual.pdf)