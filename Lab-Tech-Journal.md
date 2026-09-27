1. In todays lab we tested simple network connectivity through command tools such as ping, tracert, and nslookup
2. Ping is a useful command tool as it helps identify if there is a connectivity issue with the inputted site that was pinged. Tracert is useful as it can show where you are being routed through with the search so discrepancies can be identified.
3. The only trouble I encountered with this lab was keeping up with all the steps and understanding how to complete the necessary steps to even begin the assignment

***
Lab 2-1
A brief (one sentence) summary describing what you did in the lab. We created a LAN of 6 PC's connected to switches and we used the network to have the PC's ping each other on the LAN

Any commands or instructions that you found useful and will need to use again in the future. Ctrl was useful as it allowed me to place multiple PC's more efficiently and the green arrows helped identify if the connection between the PC and the switch was functional.

Any problems you ran into during the lab, and what troubleshooting steps you took to fix them. I did not encounter much trouble beyond having trouble downloading packet tracer

How do you deploy workstations and switches in Packet Tracer? Find the Device type section box and there should be a symbol for network devices and you can click and drag the switches symbol to add. The same can be done by clicking the end devices to add PC's

How do connect these devices with cables? In the device type section there is a symbol that looks like a lightning bolt if you click that then click copper straight through then click the PC you want to connect and click the corresponding fast ethernet then click the switch and click the corresponding switch connection location.

How do you access the command-line terminal on a Packet Tracer PC? Click on the PC you want to see the command line terminal for then click command prompt.

***
2-2
A brief (one sentence) summary describing what you did in the lab. I looked at the mac addresses of pings sent from my computer through Wireshark.

Any commands or instructions that you found useful and will need to use again in the future. Ping was useful as it allowed me to see the addresses of the files sent across the LAN

Any problems you ran into during the lab, and what troubleshooting steps you took to fix them. Problems I had where figuring out the MAC address and how to work with the Wireshark UI.

***
Lab 3-1
A brief (one sentence) summary describing what you did in the lab. We used WireShark to look at the ARP packets sent by our computer to all other computers to examine how we uncover the receivers MAC address

Any commands or instructions that you found useful and will need to use again in the future. We used ping to send files to our neighbors computer so we can examine the ACP files that where sent back and forth.

Any problems you ran into during the lab, and what troubleshooting steps you took to fix them. I didn't encounter any problems that required troubleshooting merely I just needed clarification on MAC addresses

***
Lab 3-2
A brief (one sentence) summary describing what you did in the lab. We pinged both Google's and a partner within our classes IP address and examined the MAC addresses of both of those to understand broadcasting domains.

Any commands or instructions that you found useful and will need to use again in the future. The ping command was useful so we could examine the packets and the MAC address received. Searching ICMP in the WireShark search area helped narrow down the amount of data received so WireShark only shows the pings the computer received.

Any problems you ran into during the lab, and what troubleshooting steps you took to fix them. I did not encounter any problems within the lab.

Labs will also contain specific items to include or questions to answer within your tech journal. (For this lab, you'll find them at the very end of this document.) Make sure you understand ARP ARP is the way computers find out each others MAC addresses. They ask connected computers within the LAN and if the MAC matches the receiver the receiver sends a message to the sender telling it that it has the corresponding MAC address.

Make sure you know how to capture a packet and how to look through network traffic. Packets can be captured through WireShark and pings can be looked at specifically by searching icmp and looking through the ethernet to find the destination and source MAC addresses.

***
Lab 4-1
A brief (one sentence) summary describing what you did in the lab. I used Packet Tracer to create a LAN of computer connected to switches and routers to send PDU packets to connected PC's.

Any commands or instructions that you found useful and will need to use again in the future. The ping command helped me verify that the PC's where connected and everything was properly connected.

Any problems you ran into during the lab, and what troubleshooting steps you took to fix them. I had no problems with this lab.

***
Lab 5-1
A brief (one sentence) summary describing what you did in the lab. We created a network with three subnets all connected to a central router that was configured to allow communication between the subnets.

Any commands or instructions that you found useful and will need to use again in the future. The ping command was useful as it helped prove the connection between the subnets by sending packets between them. The netstat -r command shows the PC command table that can give me additional information

Any problems you ran into during the lab, and what troubleshooting steps you took to fix them. When I sent a ping between HELLO! and Ping Me it timed out so i tried pinging again and it all went through

How did you connect to a router? We added PT-Router-NM-CFE modules to the router allowing FastEthernet on the router. With FastEthernet we could connect the routers to the switches and by giving the three FastEthernet ports different IP addresses the router could send packets from one subnetted network to another