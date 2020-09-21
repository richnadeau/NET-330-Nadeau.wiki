Tip: TO turn VLAN interface 1 back on do these on core CLI

#interface vlan 1

#no shutdown

DHCP Config

On the DHCP server, you will want to make sure you turn it on and configure it through the Service Tab.

There you will name the different pools you set up through their VLAN names and configure DHCP for the VLANs individually through these pools. 

Make sure you know all of the following for setting up the pools.

VLAN name, the default gateway for VLAN, DNS server for VLAN if one is configured, start IP address for where you want leased addresses to start on that VLAN network, the subnet mask for the VLAN, and the maximum amount of users you want to have an IP leased to at a time (make sure your network can handle the maximum amount of users you set it too before you try and set the max users).

After this is set up for each of the VLANs you will want to set the relay agent up of core router by doing these sets of commands below on core CLI and repeating for each VLAN.

#config t

#inteface vlan 100

#ip helper-address 10.23.1.2

After repeating these with all your VLANs, DHCP will be working for all of your devices across all your VLANs!