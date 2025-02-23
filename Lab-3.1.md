## Configuration
Set WKS-01 to LAN, set fw-mgmt to LAN on adapter 1 and MGMT on adapter 2. Put MGMT02 on MGMT. Put jump on MGMT (this is Wazuh)

## Summary
WKS-01: Creating a new Windows user, setting the hostname, and setting up the IP has never been easier with the power of [copying a lab from an old class](https://github.com/Timothy-Champlain/SYS-255--SEC-260/wiki/SYS255-Lab01).  For the IPv4, we do 172.16.150.50, 255.255.255.0, 172.16.150.2, 172.16.150.2, leave blank (hey this reminds me of the LAN netplan from the other page...)

Next, we go to FW01 to implement a new firewall rule, which will be rule 30 instead of rule 10 (refer to [Deliverable 3 of this lab](https://github.com/Timothy-Champlain/sec-350/wiki/Lab-1.1) for more details). Btw eth0 will remain eth0, but only because WAN is the outbound for both. DMZ outbound is eth1, LAN outbound is eth2, I have no idea what outbound MGMT would be on FW01. Source address here will be 172.16.200.0/28, since that's the network of MGMT. Oops, we don't have WAN to LAN (probably should be in Lab 2.2 which is currently incomplete), go back and do those same steps for WAN to LAN. After doing this, I confirmed I can ping 8.8.8.8 in WKS. We'll need to do the same thing as deliverable 4 (again, replace the DMZ stuff with LAN and MGMT respectively) to get DNS resolution. And it didn't even mess anything up like I was worried about. Likewise, we can also get to our Web server's HTTP page so that's deliverables 1 and 2 done

In FW-MGMT, we should take a snapshot now. Now go back to lab 1.1 and do deliverable 2 again but on fw-mgmt lol. Also makes sure the LAN is .3 and not .2, this is important. Also make sure the name server and next hop is the LAN on FW-01. 

MGMT02 time. Set up the IP, new user, and hostname in the same way as WKS-01.

We need to set up RIP now on FW01 and FW-MGMT. On FW01, we run (in config) `set protocols rip interface eth2` `set protocols rip network 172.16.50.0/29`, and on FW-MGMT, we run `set protocols rip interface eth0` `set protocols rip network 172.16.200.0/28`. Now we have internet access on mgmt02 (but not DNS, but that's an issue with the whole system). The fix should be on FW-MGMT `set service dns forwarding listen-address 172.16.200.2` `set service dns forwarding allow-from 172.16.200.0/28`.

Now we need to set up Wazuh. On jump (heretofore referred to as "Wazuh"), edit the `/etc/netplan/00-installer-config.yaml`. Should end up very similar to [this](https://github.com/Timothy-Champlain/sec-350/wiki/Configuring-a-netplan-sucks.-Let's-do-something-about-that), but with 172.16.200.10/28 and 172.16.200.2, then run `sudo netplan apply`. Set the hostname with `sudo hostnamectl set-hostname wazuh-timothy`, and create a new admin user (`sudo adduser timothy` `sudo usermod -aG sudo timothy`). Make sure you do adduser and not useradd, useradd will cause great suffering and you will have to use userdel (there will be no home directory). This works now.

Next, we unplug log01 from life support. We need to delete /etc/rsyslog.d/sec350.conf on web01, and remove a firewall rule `delete system syslog host 172.16.50.5`. 

SSH from mgmt01 into wazuh, then run some tests for dns and network connectivity. We can get the firewall configuration btw from `show configuration commands | grep -v "syslog global\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack"