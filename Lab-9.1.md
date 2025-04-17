# Lab Documentation
Enabling RDP on mgmt02 can be done through the settings, under the system/Remote Desktop. Additionally, an administrative user is needed for mgmt02, since that is the user we will use to log in. 

On edge02, we need the following configurations to be added:
* `set firewall name WAN-to-DMZ rule 20 action accept`
* `set firewall name WAN-to-DMZ rule 20 description "allow WAN to SSH to Jump on DMZ"`
* `set firewall name WAN-to-DMZ rule 20 destination address 172.16.50.4`
* `set firewall name WAN-to-DMZ rule 20 destination port 22`
* The above rule allows any box on WAN, such as Traveler, to SSH to our jump box on DMZ
* `set firewall name DMZ-to-LAN rule 10 action accept` (on my box, this is rule 11 bc rule 10 is something else)
* `set firewall name DMZ-to-LAN rule 10 description "RDP to LAN"`
* `set firewall name DMZ-to-LAN rule 10 destination address 172.16.150.3`
* `set firewall name DMZ-to-LAN rule 10 destination port 3389,3390`
* `set firewall name DMZ-to-LAN rule 10 protocol tcp_udp`
* `set firewall name DMZ-to-LAN rule 10 source address 172.16.50.4`
* The above rule allows us to RDP from jump box to our LAN; specifically the fw-mgmt IP. This matters because we're trying to get to mgmt02, which is on our MGMT zone, which has to be accessed through fw-mgmt.
* `set nat destination rule 20 description "ssh to jump"`
* `set nat destination rule 20 destination port 22`
* `set nat destination rule 20 inbound-interface eth0`
* `set nat destination rule 20 protocol tcp`
* `set nat destination rule 20 translation address 172.16.50.4`
* `set nat destination rule 20 translation port 22`
* This rule is a NAT rule that lets us ssh to jump.

On fw-mgmt, we need the following configurations to be added:
* `set nat destination rule 14 destination port 3389`
* `set nat destination rule 14 inbound-interface eth0`
* `set nat destination rule 14 protocol tcp`
* `set nat destination rule 14 translation address 172.16.200.11` 
* `set nat destination rule 14 translation port 3389`
* This rule is a nat rule which directs RDP to 172.16.200.11, our mgmt02 box.

On traveler, run `ssh -v -N -L 3390:172.16.150.3:3389 samuel@10.0.17.145`

Bearing in mind that 10.0.17.145 will be replaced with your edge02 WAN IP (in my case, 10.0.17.141) and samuel will be your administrative user. 