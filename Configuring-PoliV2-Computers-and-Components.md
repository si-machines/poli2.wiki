Some initial setup is required to have the two Poli2 computers (`poli1` and `poli2`) to be properly networked with the rest of the networked-components. 

# Configuring the Network
## Setting up the connections in Ubuntu
Each computer has an ethernet connection to the on-board router which must be specified manually to prevent conflicts with any wireless connections set up. 

Follow the following steps on **both** `poli1` and `poli2` computers:

1. Open Network Manager and select `Edit Connections`
2. Click `Add` 
3. Select `Ethernet` for the type, and click `Create`
4. Name the connection `Router`
5. Click the `IPv4 Settings` tab
6. In the lower right corner, click `Routes`
7. Ensure both the following check boxes are checked and click `Save`
8. Repeat steps 5-7 in the `IPv6 Settings` tab

## Setting up network connections for the router
[TODO]
Change the IP of the router. Bind IP addresses of the two computers.

## Change the IP Addresses of the lasers
The default IP address of the Hokukyo lasers are not in the namespace that our network is configured for. Thus, they must be changed.

Hokuyo has this IP changing tool available on their website as a download for registered users as a Windows binary. The ROS urg_node, which is what we use to fetch data from the lasers, also has a node called `change_ip_address`. This has not been tested by our group, but may work in place of the Windows tool.

## Configure the Gripper's Wireless Bridge
[TODO]
