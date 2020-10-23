How to Configure OSPF on routers (CLI). This is assuming that all your individual networks are set up.

#enable

#configure terminal

#router ospf [instance_number]

When configuring the OSPF instance number, make sure to insert all connected networks so that it can share the tables for all the networks that are directly connected to that router.

# network [network address of directly connected network] [subnet mask for network address] area 0

Repeat this for all directly connected networks.

Repeat all of this for other routers on your so that they can share their directly connected networks as well (make sure to use the same instance number as the first router for the rest or they won't communicate.

To configure clear-text authentication for OSPF so that rogue routers cannot just hop on the instance number to share bad routing tables/networks, follow these steps for each router you are configuring.

#enable

#config t

#int [interface connected to another router]

#ip ospf authentication-key [password]

#ip ospf authentication

#exit

Repeat for each interface connected to another router on your router before moving onto the next and make the password complex and make sure you are using the same password for each router as they will not communicate if there are different passwords.
