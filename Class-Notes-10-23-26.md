Into to DHCP
* Dynamic Host Configuration Protocol
* What networks configuration information does a client need to communicate: IP addresses, subnet mask, default gateway, DNS server address
* Used to dynamically (automatic) assign IP addresses to host
* DHCP server run a service to assign and track IP addresses

How DHCP Works
* Sends out a request that it doesn't have an IP and uses MAC with all F's for communication

DHCP Initialization Operations
* Discover: Client attempts to discover DHCP server
* Offer: IP lease offer from the server to client
* Request: client requests to use the IP lease sent by the server
* Acknowledgment: Server send acknowledgment to client that the lease was accepted
* These stages are often abbreviated as DORA 

DHCP Leases
* DHCP assignments are only valid for certain period of time - called the "lease time"
* Clients must "renew" their IP address with the DHCP server if they want to keep using it
* Prevent system from tying up addresses if they are no longer on the network