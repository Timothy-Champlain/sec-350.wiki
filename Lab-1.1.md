## Configuration
FW should have 3 network adapters set to WAN, DMZ, and LAN respectively. RW should have 1 network adapter set to WAN. WEB will be DMZ. LOG will also be DMZ, but we will eventually segment it off.

## Summary
### Deliverable 1
In RW I changed my password with `passwd` to the same password as my cyber login, created a new user with `sudo adduser timothy` `sudo usermod -aG sudo timothy` then set hostname with `sudo hostnamectl set-hostname rw01-timothy`. I then royally screwed up the configuration of the internet and had to revert to my snapshot and redo all that. The issue Sam and I eventually found was that I needed to change eth0 to ens160 in the config file, because that was the adapter. We got a screenshot of the web browser connecting to champlain.edu for the deliverable.

### Deliverable 2
I verified that the FW's network adapter 1 was set to WAN, adapter 2 to DMZ, and added a new adapter connected to LAN. I then took snapshots of FW and RW before doing anything else. Logging into fw01, I ran the commands `configure` `set system host-name fw01-timothy` `commit` `save` `exit` to set the hostname. Logging out and back in confirmed I did this right. 

Entering configuration again, I ran `show interfaces` and confirmed there were no DHCP addresses. With that, we run `set interfaces ethernet eth0 description SEC350-WAN`, as well as the same command to match eth1 and eth2 with TIMOTHY-DMZ and TIMOTHY-LAN, and commit and save. We then run `set interfaces ethernet [interface] address [IP/mask]` for each interface (IPs were in the spreadsheet: my eth0 (WAN) is 10.0.17.141/24, eth1 (DMZ) is 172.16.50.2/29, my eth2 (LAN) is 172.16.150.2/24). 

We need to set the default gateway and DNS server, and we do so with `set protocols static route 0.0.0.0/0 next-hop 10.0.17.2` `set system name-server 10.0.17.2`. With this, we can ping google and get the deliverable.

### Deliverable 3
We're now setting up our Rocky Web Server. First, we'll change the adapter to DMZ, and then set up our hostname and IP as in this lab: [SYS-255 Lab 03](https://github.com/Timothy-Champlain/SYS-255--SEC-260/wiki/SYS255-Lab03). The Gateway and DNS Server will be our Firewall DMZ connection for now. Set our hostname to web01-timothy, and make a new user (also in that labe). I ran a reboot (systemctl restart network wasn't working), then ifconfig to check my network. My ping to 8.8.8.8 failed, but it's supposed to do that so everything is normal. 

Back in FW, in configure, we run the commands `set nat source rule 10 description "NAT FROM DMZ to WAN"` `set nat source rule 10 outbound-interface eth0` `set nat source rule 10 source address 172.16.50.0/29` (the address is the DMZ network) `set nat source rule 10 translation address masquerade`, then commit and save. Now we can ping 8.8.8.8 but not google.com.

### Deliverable 4
`set service dns forwarding listen-address 172.16.50.2` `set service dns forwarding allow-from 172.16.50.0/29` `set service dns forwarding system` commit and save. Now we can ping google.com

### Deliverable 5
On Log (make sure it's on DMZ), start with the same stuff as deliverable 3 (nmtui, set IP and hostname, make a new user). Grab the screenshots of ifconfig and ping, then go.

### Deliverable 6
We need to install and set up httpd on web01. Run `sudo yum install httpd`, then `sudo systemctl enable httpd` `sudo systemctl start httpd`. We can check the status with `systemctl status httpd`. We'll next run `sudo firewall-cmd --get-active zones` to check what zones we have, then `sudo firewall-cmd --zone=public --add-port=80/tcp --permanent` `sudo firewall-cmd --zone=public --add-port=443/tcp --permanent` `sudo firewall-cmd --reload` to open tcp ports 80 and 443.

![{DB7D4AFB-5597-4F69-8862-C31F51EC3B18}](https://github.com/user-attachments/assets/934c3e2e-f3f3-42ad-a172-86697d2bc5c6)
Do this on RW. Make sure you change the netplan route to DMZ (the /29 network).

### Deliverable 7
We need to add port 514 on TCP and UDP on Log. Fortunately, we just went over something similar last deliverable. `sudo firewall-cmd --get-active zones` `sudo firewall-cmd --zone=public --add-port=514/tcp --permanent` `sudo firewall-cmd --zone=public --add-port=514/udp --permanent` `sudo firewall-cmd --reload`. 

Verify rsyslog is up and running on **log** with `systemctl status rsyslog` (otherwise follow the same steps as installing httpd). Now go into /etc/rsyslog.conf and uncomment the two lines under `# Provides UDP syslog reception` and `# Provides TCP syslog reception` respectively. Restart with `sudo systemctl restart rsyslog`, and then verify that the ports are working with `netstat -tupan | grep 514`. 

We need to install rsyslog on **web** now. Use the sudo yum install, then make a file with `sudo nano /etc/rsyslog.d/sec350.conf` with the singular line `user.notice @172.16.50.5`. Restart the service, then send `logger -t test TESTFROMWEB01TOLOG01`. In log, running `sudo tail -f  /var/log/messages` will display the test message (among other things). 

### Deliverable 8
This is just a layered ssh from FW->Web->Log

## Commands
`commit` `save` **Do this every time you do anything while in configure**

`configure` to enter the elevated privileges

`set system host-name [name]` to change the hostname

`set interfaces ethernet eth0 description [name]` to set the description of the interface eth0

`set interfaces ethernet eth0 address [IP/mask]` to set the IP of the interface eth0

`set protocols static route 0.0.0.0/0 next-hop 10.0.17.2` `set system name-server 10.0.17.2` to set the default gateway and DNS server at 10.0.17.2

`nmtui` to set up IP and hostname on centos