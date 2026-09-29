Determining Host Ranges
* Valid ranges for Host IP’s on a subnet are determined by:
  - Cannot be all 0’s in Host ID (refers to network itself)
  - Cannot be all 1’s in Host ID (broadcast address)

IPv4 "exhasustion"
* ALL Pv4 addresses have been assigned by IANA
* Most organizations have their own limited public IP addresses, or get some from their ISP
* Organizations typically have some more systems than public IP's

Most use Private IP ranges for internal systems
* 10.0.0.0/8
* 172.16.0.0/12
* 192.168.0.0/24
Private IP ranges are not routable on the internet

Champlain has 216.92.144.0/20
* Those IP's are used on some subnets
* But lab subnets use 192.168.0.0/24
* Wireless and some other subnets use 172.16.0.0 netwokrs
* NAT (Network Address Translation) is used to "map" private to public IP's in an efficient manner