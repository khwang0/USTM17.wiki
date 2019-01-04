|chapters | commands | purpose | example | remarks |
|---|---|---|---|---|
| 5 |`ifconfig` | to view your network interface | `ifconfig` | |
| | to edit your IP address | `ifconfig eth0 192.168.1.99/24` | /24 means 24-bits of subnet mask. | 
|12 |`ssh` | to securely remote access another computer | `ssh -l username your_server_ip` | You may use public key authentication instead of password|
|5|`arp` | To display the ARP cache tables for all interfaces | `arp -a` | It shows the *cached* value in your machine. Not necessary as the real mapping of IP to HW-address at that moment.  |
|5| `ping` | to verify a given address is reachable or not | `ping target_ip` | By default it uses ICMP protocol; not TCP or UDP |
|5| `netstat` | to display all connections | `netstat` | |
| | | to display the routing table | `netstat -r` or `netstat -rn` | |
| | | to display interace statistics | `netstat -i` or `netstat -in` | |
|5| `route` | to display the routing table | `route` | |
| | | to add a routing rule | `route add -host HOST_IP gw GATEWAY_IP` or `route add -net NET_IP/24 gw GATEWAY_IP`| /24 means 24-bits of subnet mask|
| | | to add a denying rule | `route add -host IP_ADD reject` | | 
| | | to remove a rule | `route del default` | delete the default routing rule |
|NA |`tcpdump` | to monitor incoming/outgoing traffics | `tcpdump tcp port ftp` | listen to all tcp ingress traffic into port 21 or outgoing traffic to port 21 of a remote host |
|6| `named-bootconf` | a scripting file that converts a `named.boot` file to `named.conf` | `named-bootconf < named.boot > /var/named/chroot/etc/named.conf` | |
|6| `named` | a system service - DNS server | to start it manually `/etc/init.d/named start` | config file is stored at `/etc/named.conf` |
|6| `nslookup` | to check the operation of name server setup. | `nslookup` or `nslookup www.example.com` | |
| | | to obtain a current list of root name server. | `nslookup` > `set type=NS` > `.` | press `Ctrl-D` to stop it | 
|NA | `dig` | domain information groper - to find out all information related to a specific domain. | `dig` | | 
|NA| `traceroute` | to trace the route to a destination using ICMP protocol | `traceroute -I HOST_IP` | alternatively you can use `tcptraceroute` if the router block ICMP protocol. |




