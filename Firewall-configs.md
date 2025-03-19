* **First firewall nat rule creation**
* `set nat source rule 10 "DMZ to WAN"
* `set nat source rule 10 description "NAT FROM DMZ to WAN"`
* `set nat source rule 10 outbound-interface eth0`
* `set nat source rule 10 source address 172.16.50.0/29` (DMZ network)
* `set nat source rule 10 translation address masquerade`
* **DNS setup**
* `set service dns forwarding listen-address 172.16.50.2`
* `set service dns forwarding allow-from 172.16.50.0/29`
* `set service dns forwarding system`
* `set service dns forwarding name-server`
* **Additional firewall rules**
* WAN is eth0, DMZ is eth1, LAN is eth2
* `set nat source rule 30 "MGMT to WAN"
* `set nat source rule 30 description "NAT FROM MGMT to WAN"`
* `set nat source rule 30 outbound-interface eth0`
* `set nat source rule 30 source address 172.16.200.0/28`
* `set nat source rule 30 translation address masquerade`
* `set nat source rule 40 "LAN to WAN"
* `set nat source rule 40 description "NAT FROM LAN to WAN"`
* `set nat source rule 40 outbound-interface eth0`
* `set nat source rule 40 source address 172.16.150.0/24`
* `set nat source rule 40 translation address masquerade`
* `set service dns forwarding listen-address 172.16.150.2`
* `set service dns forwarding allow-from 172.16.150.0/24`
* `set service dns forwarding listen-address 172.16.200.2`
* `set service dns forwarding allow-from 172.16.200.0/28`
* **setting policy zones**
* `set zone-policy zone WAN interface eth0`
* `set zone-policy zone DMZ interface eth1`
* `set zone-policy zone LAN interface eth2`
* **WAN-to-DMZ**
* `set firewall name WAN-to-DMZ default-action drop`
* 
* **DMZ-to-WAN**
* `set firewall name DMZ-to-WAN default-action drop`