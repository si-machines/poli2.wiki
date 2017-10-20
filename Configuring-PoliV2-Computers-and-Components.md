Some initial setup is required to have the two Poli2 computers (`poli1` and `poli2`) to be properly networked with the rest of the networked-components. 

# Configuring the Network
## Setting up the connections in Ubuntu
Each computer has an ethernet connection to the on-board router which must be specified manually to prevent conflicts with any wireless connections set up. 

     auto lo
     iface lo inet loopback
     auto eno1
     iface eno1 inet static
     address 10.66.171.24
     netmask 255.255.255.0

Follow the following steps on **both** `poli1` and `poli2` computers:

1. Edit `/etc/network/interfaces` file with sudo
2. Fill in the file with the above codeblock
3. Changes the IP address after `address` to match the IP of the computer whose file you're editing. Note that this gets set by DHCP handling of the router. See `Setting Up Network Connections for Router` for more information. In this case, 10.66.171.24 corresponds to `poli2` on the Poli-2.4G-1 network.
4. Restart computer.

## Setting up network connections for the router
[TODO]
Change the IP of the router. Bind IP addresses of the two computers.

## Change the IP Addresses of the lasers
The default IP address of the Hokukyo lasers are not in the namespace that our network is configured for. Thus, they must be changed.

Hokuyo has this IP changing tool available on their website as a download for registered users as a Windows binary. The ROS urg_node, which is what we use to fetch data from the lasers, also has a node called `change_ip_address`. This has not been tested by our group, but may work in place of the Windows tool.

## Configure the Gripper's Wireless Bridge
[TODO]
