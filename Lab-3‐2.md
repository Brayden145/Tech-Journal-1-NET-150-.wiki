A brief (one sentence) summary describing what you did in the lab.
We pinged both Google's and a partner within our classes IP address and examined the MAC addresses of both of those to understand broadcasting domains.

Any commands or instructions that you found useful and will need to use again in the future.
The ping command was useful so we could examine the packets and the MAC address received. Searching ICMP in the WireShark search area helped narrow down the amount of data received so WireShark only shows the pings the computer received.

Any problems you ran into during the lab, and what troubleshooting steps you took to fix them.
I did not encounter any problems within the lab.

Labs will also contain specific items to include or questions to answer within your tech journal. (For this lab, you'll find them at the very end of this document.)
Make sure you understand ARP
ARP is the way computers find out each others MAC addresses. They ask connected computers within the LAN and if the MAC matches the receiver the receiver sends a message to the sender telling it that it has the corresponding MAC address.

Make sure you know how to capture a packet and how to look through network traffic.
Packets can be captured through WireShark and pings can be looked at specifically by searching icmp and looking through the ethernet to find the destination and source MAC addresses.