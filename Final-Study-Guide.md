**OSI Layer 1-4**
The OSI Model breaks networking into 7 layers; the bottom 4 handle how bits physically move and get delivered to the right process.
* Layer 1; Physical; Transmits raw bits over a physical medium (cable, radio, fiber); data unit: bit; Cables, hubs, repeaters, NICs (electrical/optical signals)
* Layer 2; Data Link; Packages bits into frames, handles MAC addressing and error detection on the local link; data unit frame; Switches, bridges, MAC addresses, Ethernet, ARP
* Layer 3; Network; Logical addressing and routing between different networks; Packet; Routers, IP addresses, ICMP
* Layer 4; Transport; End-to-end delivery, segmentation, flow control, reliability, Segment (TCP) Datagram (UDP); TCP, UDP, port numbers

**Network Devices by OSI Layer**
* Device Hub; OSI Layer 1 (Physical); Function Repeats incoming bits out every other port; no intelligence, creates one shared collision domain; Configuration needed None — plug-and-play, no addressing or logic
* Device Switch; OSI layer 2 (Data Link); Learns MAC addresses per port, forwards frames only to the destination port, separates collision domains; Configuration needed Little to none for basic use; VLANs, trunking, port security for advanced use
* Device Multilayer Switch; OSI layer 2 and 3; Function Does everything a switch does, plus can route between VLANs/subnets using IP (Layer 3 switching); Configuration needed VLAN setup, inter-VLAN routing (SVIs), IP addressing on VLAN interfaces
* Device Router; OSI layer 3 (Network); Function Forwards packets between different networks/subnets based on IP address, maintains a routing table; Configuration needed IP addresses per interface, routing (static or dynamic protocol), default gateway/next hop

**Addressing**
* A MAC address is 48 bits, written as 12 hexadecimal digits in 6 pairs, separated by colons or hyphens: 00:1A:2B:3C:4D:5E

**OUI vs UID**
* First 3 bytes (24 bits) = Organizationally Unique Identifier (OUI) — identifies the vendor/manufacturer (e.g., 00:1A:2B might map to a specific company, assigned by the IEEE)
* Last 3 bytes (24 bits) = Universal/Unique Identifier (UID) — a serial number assigned by that manufacturer, unique to that specific device

**IPv4 Addresses**
* 32 bits, written as 4 decimal numbers (0–255) separated by periods (dotted decimal): 192.168.1.113

**Network ID vs Host ID**
* The subnet mask determines which bits of the IP address are the network portion vs. the host portion:
*   Bits where the mask is 1 = Network ID (identifies the subnet)
*   Bits where the mask is 0 = Host ID (identifies the specific device on that subnet)

**Reserved/Private IP ranges**
* Class A; 10.0.0.0 - 10.255.255.255; CIDR 10.0.0.0/8
* Class B; 172.16.0.0 - 172.31.255.255; CIDR 172.16.0.0/12
* Class C; 192.168.0.0 - 192.168.255.255; CIDR 192.168.0.0/16

**Subnet Mask Allocation for hosts/VLSM**
* VLSM (Variable Length Subnet Masking) lets you allocate different-sized subnets to different needs instead of one fixed size for the whole network — e.g., a /26 for 60 hosts and a /30 for a point-to-point router link, carved from the same address block.
/24 | 255.255.255.0 | 256 | 254
/25 | 255.255.255.128 | 128 | 126
/26 | 255.255.255.192 | 64 | 62
/27 | 255.255.255.224 | 32 | 30
/28 | 255.255.255.240 | 16 | 14
/29 | 255.255.255.248 | 8 | 6
/30 | 255.255.255.252 | 4 | 2

**Wildcard Mask**
* The inverse of a subnet mask — used in ACLs and routing protocols like OSPF to specify which bits to ignore (match any value) vs. check. Calculated as 255.255.255.255 − subnet mask.

**Switches and Routers**
* Topology Bus; Layout All devices share one backbone cable; Trade-off simple/cheap, but one cable break can down the whole segment
* Topology Star; Layout Every device connects to a central swithc/hub; Trade-off A single cable failure only affects that device; most common today
* Topology Ring; Layout Devices connected in a closed loop; Trade-off Data travels device to device around the loop
* Topology Mesh; Layout every device connects to every other device; Trade-off highly redundent, but expensive/complex to wire

MAC Address Tables
* A switch builds this table by reading the source MAC address of every incoming frame and recording which port it arrived on. When a frame needs to go to a known MAC, the switch forwards it out only that port instead of flooding every port.

Routing Tables
* A router's routing table lists known destination networks and which interface/next-hop to use to reach them. Entries come from directly connected networks, static routes, or dynamic routing protocols.

Default Gateway
* The router interface a host sends traffic to when the destination is outside its own local subnet — the "exit point" off the local network.

Static Vs Dynamic Routing
* Static routing: Routes manually entered by an administrator. Predictable and secure, but doesn't adapt automatically if the network changes and doesn't scale well on large networks.
* Dynamic routing: Routers use a routing protocol (RIP, OSPF, etc.) to automatically learn and share routes with each other. Adapts to network changes, but uses more overhead/bandwidth and is more complex to configure.

Wireless Routing
* A wireless router combines router functionality with a wireless access point, allowing devices to join the network over radio (Wi-Fi) instead of a cable, then routing their traffic the same way a wired router would.

VLANs
* A VLAN (Virtual LAN) logically separates a single physical switch into multiple broadcast domains, as if they were separate physical networks — used for security, traffic management, and organizing departments/groups without needing separate physical switches. Devices in different VLANs need a router or multilayer switch (inter-VLAN routing) to communicate.

Wireless Networking Terms
* SSID - Service Set Identifier — the network name broadcast by a wireless access point
* Access Point(AP) - A device that lets wireless clients connect to a wired network
* Channel - A specific frequency range an AP transmits on, within its band (e.g., 2.4 GHz or 5 GHz) — chosen to avoid interference with nearby APs
* WPA2 - Wi-Fi Protected Access 2 — the encryption/security standard used to protect wireless traffic
* DHCP - Dynamic Host Configuration Protocol — automatically assigns IP addresses (and other settings) to devices joining the network

**Commands**
ipconfig - Displays the local machine's IP configuration. ipconfig alone shows a quick summary (IP, subnet mask, default gateway); ipconfig /all shows full details (MAC address, DHCP server, DNS servers, lease times, etc.)
IPv4 Address. . . . . . . . . . . : 192.168.1.113
Subnet Mask . . . . . . . . . . . : 255.255.255.0
Default Gateway . . . . . . . . . : 192.168.1.250

Ping - Sends ICMP echo request packets to a target host to test basic connectivity/reachability and round-trip time. A reply confirms the host is reachable; "Request timed out" means no reply was received.
Pinging 192.168.1.1 with 32 bytes of data:
Reply from 192.168.1.1: bytes=32 time=1ms TTL=64
Reply from 192.168.1.1: bytes=32 time<1ms TTL=64

Tracert - Traces the path (hop by hop) that packets take to reach a destination, showing each router along the way and the round-trip time to each hop. Useful for identifying where along a path a connection is failing or slow.
Tracing route to example.com [93.184.216.34]
  1    1 ms    1 ms    1 ms  192.168.1.250
  2   12 ms   11 ms   12 ms  10.10.0.1
  3   24 ms   23 ms   24 ms  93.184.216.34

nslookup - Queries DNS servers to resolve a domain name to its IP address (or vice versa) — used to troubleshoot DNS issues
> nslookup example.com
Server:  dns.google
Address:  8.8.8.8

Name:    example.com
Address:  93.184.216.34

**Protocols**
* ICMP layer 3 (network) - Used for diagnostics and error reporting (e.g., ping and tracert both rely on ICMP)
* ARP layer 2/3 boundary - Resolves a known IP address to its corresponding MAC address on the local network
* DHCP application (uses UDP) - Automatically assigns IP addresses and network configuration (subnet mask, gateway, DNS) to devices
* HTTP 7 (Application) - Protocol for transferring web pages/data between browsers and web servers (unencrypted; HTTPS adds encryption)
* RIPv2 3 (routing protocol) - Distance-vector dynamic routing protocol; picks routes based on hop count (max 15 hops)
* OSPF 3 (routing protocol) - Link-state dynamic routing protocol; picks routes based on cost/bandwidth, converges faster and scales better than RIP

**IGP vs EGP**
* IGP (Interior Gateway Protocol): Routes within a single autonomous system (one organization's network) — e.g., RIP, OSPF, EIGRP
* EGP (Exterior Gateway Protocol): Routes between different autonomous systems (e.g., between ISPs, across the internet) — e.g., BGP (Border Gateway Protocol)