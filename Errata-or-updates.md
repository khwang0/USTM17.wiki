* P.4: Task 1.3 d) Instead of using telnet, we use ssh instead. Type `ssh itc1??` to connect to machine `itc1??`. Replace ?? by some numbers from 01 to 40.
* P.7: Task 2.4. The EEE network address 143.89.44.0 is forbidden from access. Thus, we assume that the machine itc136 is indeed the entire EEE network. 
* P.7: Task 2.4. Add the word *only* after each of the sub-tasks. E.g. 2.4.1. access all EEE network's machine only.
* P.9: Task 2.8 a) telnet to the host `ptt.cc`
* P.9: Task 2.8 b) Type `service iptables stop` > `service vsftpd start` to make your ftp server ready.
* P.9: Task 2.8 To carry out the tasks, you need another machine to remote access your computer. You can do it with a partner or remote access another machine using ssh with another terminal.
* P.10: Task 3.1 (ii) has been finished for you already.
* P.11: Before perform 3.1.2, type `domainname domain1??`.
* P.12: Task 3.1.6.7, add a dot (.) below `set type=ns`.
* P.14: Cross out the first server `eesvr4.ee.ust.hk`.
* P.14: Change `traceroute -I` to `tcptraceroute` if you have encountered `* * *` during your traceroute. Some of the routers will block icmp packets and the probing will fail.
* P.14: Optionally, use `whois` to view the ownership of an IP address. 
* P.15: Task 4.1. (i) Note that root is not allowed to use ftp service for security purpose. To verify ftp is really working, you need to add a normal user account first. If you are using itc99, please add an account student99 by the following command and use this account to login to your ftp service.
```
adduser student99
passwd student99   # you need to type password for the user.
```
* P.15: Task 4.1 ii) We are not using telnet service. Change **telnet** to **ssh**. By default ssh is enabled in your machine and you do not need to restart xinetd as written in your workbook. Note: The service daemon for vsftp and ssh are `vsftpd` and `sshd` respectively. 
* P.16: `rlogin` is obsolete and please complete this page of workbook using [Task 4.2 - SSH with public key](./Task-4.2---SSH-with-public-key)
* P.18: Task 5.1.4 "amend all section..." so that the target **all** contains the bold words only: **passwd group hosts services protocols shadow**.
* P.18: Task 5.2 Change the word **Countercheck** to **Edit**
* P.18: Task 5.3 Use ssh instead of telnet.
* P.19: Before performing the task, stop your iptable in both server and client by `service iptables stop`
* P.23: Change Q4 answers `rsh` to `ssh`, `rlogin` to `slogin`, `rcp` to `scp`.
* P.24: Change Q7 answers `rexec` to `ssh`, `rlogin` to `slogin`, `rcp` to `scp`. 

