One sentence summery of the lab
I dynamically configured three routers within 5 networks using RIPv2 and proved that they can communicate with each other by observing the dynamic communication between them

Useful commands I used within the lab
Config helped me edit the router, router rip helped me dynamically route the router, version 2 told the routers that I am using RIPv2, the network command helped me put in the networks that the router should share with other routers.

Add an entry for configuring RIPv2 on Cisco
Enable RIP by using the router rip global config command R1(config)# router rip
Instruct the router to use RIPv2 with the version 2 command R1(config-router)# version 2
Telling the RIP which connected networks to advertise by using one or more network commands R1(router-config)#network 192.168.3.0
