LAN - connection of devices on the same local network
* Means a device on a LAN can only communicate NIC-to-NIC
* NIC's will only pay attention to packets with its own MAC address as the destination MAC
* OR - Layer 2 broadcasts with all FF's in the destination MAC
  - F is equal to 15 in decimal and 1111 in binary

Hubs - are "dumb" Layer 1 devices
* They do not inspect any packets addresses - just send all packets out all ports
* The NICS will accept or discard based on the MAC
* Most modern LANS used a switch star topology

Switches - store MAC address and port information in a table
* Different names for tables
* Learn addresses by watching packets
* When switch is first turned on, it acts like a hub until table is built

Hubs vs Switches
* Hubs are layer 1 device while switches are layer 2 devices
* Hubs only send stuff in one interface while Switches use MAC address tables

ARP - Address Resolution Protocol
* Send broadcasts to all F's in the MAC address asking who is using 192.168.1.12. The corresponding computer replies with there MAC
* The equivalent of asking google maps to find where the address is
* On modern networks, ARP and other broadcasts will cause problem with more then a few thousand(one of the reasons we created networks)
* These networks are connected by routers
