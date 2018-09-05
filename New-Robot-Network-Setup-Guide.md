This page details how to configure a new robot. For existing robots, these steps have already been carried out and do not need to be done again. In this guide, `x1` and `x2` are used to refer to both your machines, such as `moe1` and `moe2`.

The Segway RMP base is set in the 10.66.171.x sub net. This requires us to change all other networked devices (router, lasers, computers) to accept being addressed in this range. For simplicity, we try to keep all IP addresses consistent across all robots. Reference the table below when setting the IPs of the various components.

    Wireless router - 10.66.171.1 
    wifi bridge - 10.66.171.2
    x1 - 10.66.171.11
    x2 - 10.66.171.12

    # Segway only
    RMP-110 - 10.66.171.5
    Hokuyo 30EW - 10.66.171.11
    Hokuyo 10LX - 10.66.171.12

# Configuring the Network
## Setting up the connections in Ubuntu
Each computer has an ethernet connection to the on-board router which must be specified manually to prevent conflicts with any wireless connections set up. 

     auto lo
     iface lo inet loopback
     auto <interface>
     iface <interface> inet static
     address 10.66.171.24
     netmask 255.255.255.0

Follow the following steps on **both** `x1` and `x2` computers:

1. Run `ifconfig` and find the ethernet interface's name. It may be called `eno1` or `enp1wlx2` or something like that. It changes from computer to computer.
1. Edit `/etc/network/interfaces` file with sudo, replacing <interface> with the interface name you just found.
1. Fill in the file with the above codeblock
1. Changes the IP address after `address` to match the IP of the computer whose file you're editing. Note that this gets set by DHCP handling of the router. See `Setting Up Network Connections for Router` for more information. In this case, 10.66.171.24 corresponds to `poli2` on the Poli-2.4G-1 network.
1. Restart computer.

## Setting up network connections for the router
When setting up the main router, you need to change the router's IP address to **10.66.171.1**.

While you're there, change the network name to something appropriate (SSID = PoliV2-1) that won't cause collisions with existing robot networks.

Finally, go to the DHCP client table. Here you will be able to bind IP addresses of important components.
You will need to bind the IPs of the wireless bridge, `poli1`, and `poli2` at a minimum.

If you ever want to network your laptop or wireless lab computer, you assign that NIC its own IP address on the router, just as you did for the above components. Binding your IP prevents getting kicked off the ROS network when your IP lease expires. You can read more about ROS networking [here](http://wiki.ros.org/ROS/NetworkSetup).

## Change the IP Addresses of the lasers
The default IP address of the Hokukyo lasers are not in the namespace that our network is configured for. Thus, they must be changed.

Hokuyo has this IP changing tool available on their website as a download for registered users as a Windows binary. The ROS urg_node, which is what we use to fetch data from the lasers, also has a node called `change_ip_address`. This has not been tested by our group, but may work in place of the Windows tool.