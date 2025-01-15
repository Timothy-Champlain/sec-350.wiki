## Configuration
FW should have 3 network adapters set to WAN, DMZ, and LAN respectively. RW should have 1 network adapter set to WAN.

## Summary
### Deliverable 1
In RW I changed my password with `passwd` to the same password as my cyber login, created a new user with `sudo adduser timothy` `sudo usermod -aG sudo timothy` then set hostname with `sudo hostnamectl set-hostname rw01-timothy`. I then royally screwed up the configuration of the internet and had to revert to my snapshot and redo all that. **Still working on this**

### Deliverable 2
I verified that the FW's network adapter 1 was set to WAN, adapter 2 to DMZ, and added a new adapter connected to LAN. I then took snapshots of FW and RW before doing anything else. Logging into fw01, I ran the commands `configure` `set system host-name fw01-timothy` `commit` `save` `exit` to set the hostname. Logging out and back in confirmed I did this right. 

Entering configuration again, I ran `show interfaces` and confirmed there were no DHCP addresses. With that, we run `set interfaces ethernet eth0 description SEC350-WAN`, as well as the same command to match eth1 and eth2 with TIMOTHY-DMZ and TIMOTHY-LAN, and commit and save. We then run `set interfaces ethernet [interface] address [IP/mask]` for each interface (IPs were in the spreadsheet: my eth0 (WAN) is 10.0.17.141/24, eth1 (DMZ) is 172.16.50.2/29, my eth2 (LAN) is 172.16.150.2/24). 

We need to set the default gateway and DNS server, and we do so with `set protocols static route 0.0.0.0/0 next-hop 10.0.17.2` `set system name-server 10.0.17.2`. 

## Commands
`commit` `save` **Do this every time you do anything while in configure**

`configure` to enter the elevated privileges

`set system host-name [name]` to change the hostname

`set interfaces ethernet eth0 description [name]` to set the description of the interface eth0

`set interfaces ethernet eth0 address [IP/mask]` to set the IP of the interface eth0

`set protocols static route 0.0.0.0/0 next-hop 10.0.17.2` `set system name-server 10.0.17.2` to set the default gateway and DNS server at 10.0.17.2