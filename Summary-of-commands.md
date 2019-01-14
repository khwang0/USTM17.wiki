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
|NA | `whois` | to find out the owner of a particular IP address | `whois HOST_IP` | | 
|NA| `vsftpd` | FTP server. For demostration purpose. | start by `/etc/init.d/vsftpd start` | remember to turn of iptables first. Also, root account in ftp is denied by default for security purpose. |
|12|`ssh-keygen` | Generate ssh public key. | `ssh-keygen` | A pair of public-private key will be generated in the folder `~/.ssh`|
|12|`scp` | Copy file to a remote machine securely | `scp FILE_TO_COPY USERNAME@HOST:./` | `-r` if you want to copy a folder | 
|14| `exportfs` | To setup the NFS configuration files | `exportfs` | | 
|14| `nfs` | NFS server. | To start it `/etc/init.d/nfs start` | | 
|14| `showmount` | To show the NFS you have shared | `showmount -e` | |
| | | To show the NFS that are mounting | `showmount -a` | |
|14| `mount` | To mount a remote NFS directory to your local host | `mount -t nfs HOST:/PATH LOCAL_PATH` | | | `find` | Find files that fulfill certain patterns | `find /etc -name "*rc"` | find all file with the suffix rc under the directory /etc. |
|9 | `iptables` | Firewall. To view it. | `iptables -L` | |
||| To insert a new rules | `iptables -I RH-Firewall-1-INPUT 1 -p TCP -j REJECT` | insert at the row 1 of the chain RH-Firewall-1-INPUT that rejects all TCP connection. |
||| To remove an existing rules | `iptables -D RH-Firewall-1-INPUT 10` | delete the 10th rules of the chain RH-Firewall-1-INPUT |



