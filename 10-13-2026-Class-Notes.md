Why Routing
* Routers are devices that transfer packets between different networks
* IP network uses the NET ID portion of the IP address to identify the specific network
* Having no routers would be like having no Post offices
* Smallest a network ID can be is 8 while the largest is 30
Switching to Layer 2
* Look at the Layer 2 headers and monitor the MAC address
* Switches keep track of MAC address
At a minimum, router tables need to have:
* Network address
* Subnet Mask
* Next Hop
* Interface
Default route - or Gateway of Last Resort
* Routers can also add a "Defualt Route" to their table
* This route will be used by default if the destination 
How are Routing Tables Built
Static
* Network admins can type them int the router configuratrion
* IP route 192.168.4.0 255.255.255.0 192.168.3.2 FA0/1
* Does not scale well
Dynamic
* Use protocols that the routers can send routing table information to their neighbors