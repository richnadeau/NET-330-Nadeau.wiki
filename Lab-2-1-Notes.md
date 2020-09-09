
VLAN  | VLAN_NAME  | Hosts Needed |  Network |  Netmask |  Router Address

1  |  Management   | 250  |  10.23.1.0/24  |  255.255.255.0   | 10.23.1.1

100  |  FacStaff  |  200  |  10.23.12.0/24  |  255.255.255.0  |  10.23.12.1

110  |  Student  |  450  |  10.23.2.0/23  |  255.255.254.0  |  10.23.2.1

130  |  StuLab1  |  35  |  10.23.13.0/26  |  255.255.255.192  |  10.23.13.1

140  |  StuLab2  |  35  |  10.23.13.64/26  |  255.255.255.192  |  10.23.13.65

200  |  StuWireless  |  900  |  10.23.4.0/22  |  255.255.252.0  |  10.23.4.1

210  |  FSWireless  |  650  |  10.23.8.0/22  |  255.255.252.0  |  10.23.8.1

To configure anything on the switch use #enable and then #config t

To create Vlans on switch:

#vlan 100 name FacStaff

To assign vlan to switch port

#interface FastEthernet0/4

#switchport access vlan 100

TIP: to do a range of ports you can type in like this to save time:

#interface range FastEthernet 0/4-12

#switchport access vlan 100

To start to configure routing on core switch use command ip routing:

#ip routing

To start configuring core switches for routing with VLANS type this in CLI: 

#configure terminal

#interface vlan 100

#ip address 10.23.12.1 255.255.255.0

and Repeat with all your VLANs


