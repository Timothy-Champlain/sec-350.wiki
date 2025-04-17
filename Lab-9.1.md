# Lab Documentation
Enabling RDP on mgmt02 can be done through the settings, under the system/Remote Desktop. Additionally, an administrative user is needed for mgmt02, since that is the user we will use to log in. 

On edge02, we need the following configurations to be added:
* `set firewall 

On fwmgmt, we need the following configurations to be added:
* `set nat destination rule 10 destination port 3389`
* `set nat destination rule 10 inbound-interface eth0`
* `set nat destination rule 10 protocol tcp`
* `set nat destination rule 10 translation address 172.16.200.11` 
* `set nat destination rule 10 translation port 3389`

On traveler, run `ssh -v -N -L 3390:[172.16.150.3:3389](http://172.16.150.3:3389/) samuel@10.0.17.145`

Bearing in mind that 10.0.17.145 will be replaced with your edge02 WAN IP (in my case, 10.0.17.141) and samuel will be your administrative user. 