# Introduction
This page details how to configure a new robot. For existing robots, these steps have already been carried out and do not need to be done again. In this guide, `x1` and `x2` are used to refer to both your machines, such as `moe1` and `moe2`.

The Segway RMP base is set in the 10.66.171.x sub net. This requires us to change all other networked devices (router, lasers, computers) to accept being addressed in this range. For simplicity, we try to keep all IP addresses consistent across all robots. Reference the IP Lookup Table below when setting the IPs of the various components.

## IP Lookup Table
| **Device**                      | **IP Address** |
|---------------------------------|----------------|
| Safe DHCP Range                 | 10.66.171.2 to 10.66.171.150 |
| Router                          | 10.66.171.1    |
| Wireless Bridge (if applicable) | 10.66.171.2    |
| `x1`                            | 10.66.171.11   |
| `x2`                            | 10.66.171.12   |

**Segway Base Only**

| **Device**                      | **IP Address** |
|---------------------------------|----------------|
| RMP-110                         | 10.66.171.5    |
| Hokuyo 30EW                     | 10.66.171.11   |
| Hokuyo 10LX                     | 10.66.171.12   |


# Step 1: Setting Up Your Router
This step could be done from any OS but here we assume you're on Linux.
1. Connect a computer to the router via Ethernet cable.
1. Connect your computer to the wired network. This may happen automatically. If not, use the network menu on your computer to connect to the wired connection, which may be named something like "Auto Ethernet."
1. Find the router's current IP address (which we are going to change in a bit). One way to find it is by running the terminal command `ip route show | grep -i 'default via'| awk '{print $3 }'`.
1. Log in to the router by navigating to its IP address (which you just found in the prior step) in a web browser. The password for the router will either be one of the lab's default passwords, or the manufacturer's default. If none of the lab standard passwords work, Google "default password <my router model>" to find the default password. 
1. Change the router's own IP address to the address listed in the IP Lookup Table above.
1. Change the wireless network names. The standard names for the 2.5 GHz and 5 GHz networks are `x-2.4G` and `x-5G`. Example: `poli-2.4G`, `poli-5G`.
1. Modify the DHCP range, if needed. The DHCP range must include all addresses you wish to assign. To be safe, use the Safe DHCP Range in the IP Lookup Table.
1. Assign IP addresses of important network components that are on this robot. Depending on the router, you may have to go to a section called "Network Map" or "DHCP client table." Look for words such as "assign IP", "bind IP", or "reserve IP." Assign addresses for `x1`, and `x2` at a minimum (using the addresses listed at the top of this page) so that their IP addresses remain the same all the time, and you may also need to assign the wireless bridge, gripper, base, or anything else that attaches via network.

> Note: If you ever want to network your laptop or wireless lab computer, you assign that NIC its own IP address on the router, just as you did for the above components. Assigning your IP prevents getting kicked off the ROS network when your IP lease expires. You can read more about ROS networking [here](http://wiki.ros.org/ROS/NetworkSetup).

# Step 2: Setting up the connections in Ubuntu
Each computer has an ethernet connection to the on-board router which must be specified manually to prevent conflicts with any wireless connections set up. 

## Reference Code
     auto lo
     iface lo inet loopback
     auto <interface>
     iface <interface> inet static
     address <address>
     netmask 255.255.255.0

## Procedure
Follow the following steps on **both** `x1` and `x2` computers:

1. Run `ifconfig` and find the ethernet interface's name. It may be called `eno1` or `enp1wlx2` or something like that. It changes from computer to computer.
> If you have multiple `en*****` interfaces listed, this means your computer has more than one port. You may have to experiment plugging the cable into different ports or changing which interface you're specifying in the `/etc/network/interfaces` file in the next step.
1. Edit `/etc/network/interfaces` file with root privileges (one command to do this would be `sudo gedit /etc/network/interfaces`). Make its contents the same as the Reference Code listed above.
1. Replace `<interface>` with the interface name from the first step. Replace `<address>` with the IP of the computer whose file you're editing (which can be found in the output from `ifconfig`). Note that this gets set by DHCP handling of the router, so it must match the address you set when you set up the router.
1. Restart computer.
1. Check that you can access the internet: `ping google.com` and the router: `ping 10.66.171.1`.

# Step 3 (optional, as needed): Change the IP Addresses of the lasers
The default IP address of the Hokukyo lasers are not in the namespace that our network is configured for. Thus, they must be changed.

Hokuyo has an IP changing tool available on their website as a download for registered users as a Windows binary. The ROS urg_node, which is what we use to fetch data from the lasers, also has a node called `change_ip_address`. This has not been tested by our group, but may work in place of the Windows tool.