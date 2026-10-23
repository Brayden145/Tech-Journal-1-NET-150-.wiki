One sentence summery of the lab
* We dynamically routed three networks together using ospf.

Any useful commands within the lab
* router ospf 1 allows you to route the router using ospf
* show ip route ospf shows the ips of connected router networks
* show ip ospf neighbor shows the ip of directly connected networks

Any problems with the lab
I did not encounter any problems with this lab

Add an entry for configuring OSPFv2 on Cisco
* enter the CLI tab and enter "config" mode
* router ospf 1
* network (network address) (wildcard/opposite of subnet address) (area of the network)