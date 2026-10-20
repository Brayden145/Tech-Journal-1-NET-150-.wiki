Routing Tables
* Network Address
* Subnet Mask
* Next Hop
* Interface

Dynamic Routing
* Use protocols so that the router can send routing table information to their neighbors

Why use Routing Protocols
* Routing protocols allow router to "talk" to each other
* Dynamic/automatic creation of tables

Routing Protocols
* Routing protocols are just protocols
* Routers use the protocols to send info (packets) to one another about networks and how to access them
* Routers use the info to build their oruting table

RIP (Routing Information Protocol)
* Hey I have the following networks 10.0.0.0/8 and 192.18.1.252/30
* Hey I have the following networks 192.168.1.252/30 and 192.168.1.248/30
* Hey I have the following networks 20.0.0.0/8 and 192.168.1.248/30

Routing Protocols
* routers use these protocols to exchange routing information with each other
* IGP is used to refer to the process running on routers inside an organization network
* EGP is used to refer to the process running between routers bordering directly connected ISP networks

What is an IGP
* Interior Gateway Protocol
* Within an orginization
* Carries information about internal infrastructure prefixes
* Widely used IGP's: RIPv2, OSPF, and ISIS

What is EGP
* Exterior Gateway Protocol
* Used to convey routing information between originizations
* De-coupled from the IGP
* Currently widely-use EGP is BGP (Boarder Gateway Protocol)

Why do we need an EGP
* Scaling to large networks (hierarchy and limit scope of failure)
* Define Administrative Boundary
* Policy (control reachability of prefixes, merge separate organizations, connect multiple IGP's

Dynamic IGP Types
* Distance Vector like RIPv2
* Routers send out broadcasts/multicasts with their routing table
* Other routers listen, and update their tables accordingly
* Typically send tables every 30-60 seconds
* Routing preference is based solely on hops (how many routers between networks)
* Very easy to configure - great for simple/smaller networks but noisy (lot's of broadcasts), slow to converge, does not scale to large or complex networks

Configure RIPv2 on Packet Tracer
* Enable RIP by using the router rip global config command R1(config)# router rip
* Instruct the router to use RIPv2 with the version 2 command R1(config-router)# version 2
* Telling the RIP which connected networks to advertise by using one or more network commands R1(router-config)#network 192.168.3.0