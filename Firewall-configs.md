## FW-01/Edge-02
### Setting interfaces
* `set interfaces ethernet eth0 description SEC350-WAN`
* `set interfaces ethernet eth1 description SEC350-DMZ`
* `set interfaces ethernet eth2 description SEC350-LAN`
* `set interfaces ethernet eth0 address 10.0.17.141/24`
* `set interfaces ethernet eth1 address 172.16.50.2/29`
* `set interfaces ethernet eth2 address 172.16.150.2/24`
* `set protocols static route 0.0.0.0/0 next-hop 10.0.17.2`
* `set system name-server 10.0.17.2`
### NAT rules
* `set nat source rule 10 description "NAT FROM DMZ to WAN"`
* `set nat source rule 10 outbound-interface eth0`
* `set nat source rule 10 source address 172.16.50.0/29`
* `set nat source rule 10 translation address masquerade`
* `set nat source rule 20 description "NAT FROM LAN to WAN"`
* `set nat source rule 20 outbound-interface eth0`
* `set nat source rule 20 source address 172.16.150.0/24`
* `set nat source rule 20 translation address masquerade`
* `set nat source rule 30 description "NAT FROM MGMT to WAN"`
* `set nat source rule 30 outbound-interface eth0`
* `set nat source rule 30 source address 172.16.200.0/28`
* `set nat source rule 30 translation address masquerade`
### DNS setup
* `set service dns forwarding listen-address 172.16.50.2`
* `set service dns forwarding allow-from 172.16.50.0/29`
* `set service dns forwarding system`
* `set service dns forwarding name-server`
* `set service dns forwarding listen-address 172.16.150.2`
* `set service dns forwarding allow-from 172.16.150.0/24`
* `set service dns forwarding listen-address 172.16.200.2`
* `set service dns forwarding allow-from 172.16.200.0/28`
### Setting policy zones
* `set zone-policy zone WAN interface eth0`
* `set zone-policy zone DMZ interface eth1`
* `set zone-policy zone LAN interface eth2`
### WAN-to-DMZ
* `set firewall name WAN-to-DMZ default-action drop`
* `set firewall name WAN-to-DMZ enable-default-log`
* `set zone-policy zone DMZ from WAN firewall name DMZ-to-WAN`
* `set firewall name WAN-to-DMZ rule 10 action accept`
* `set firewall name WAN-to-DMZ rule 10 description "Allow HTTP from WAN to DMZ"`
* `set firewall name WAN-to-DMZ rule 10 destination address 172.16.50.3`
* `set firewall name WAN-to-DMZ rule 10 destination port 80`
* `set firewall name WAN-to-DMZ rule 10 protocol tcp`
* `set firewall name WAN-to-DMZ rule 15 action accept`
* `set firewall name WAN-to-DMZ rule 15 description "Allow DNS from WAN to DMZ"`
* `set firewall name WAN-to-DMZ rule 15 destination port 53`
* `set firewall name WAN-to-DMZ rule 15 protocol udp`
* `set firewall name WAN-to-DMZ rule 20 action accept`
* `set firewall name WAN-to-DMZ rule 20 description "allow WAN to SSH to Jump on DMZ"`
* `set firewall name WAN-to-DMZ rule 20 destination address 172.16.50.4`
* `set firewall name WAN-to-DMZ rule 20 destination port 22`
* `set firewall name WAN-to-DMZ rule 20 protocol tcp`
* `set firewall name WAN-to-DMZ rule 1 action accept`
* `set firewall name WAN-to-DMZ rule 1 description "Allow established connections"`
* `set firewall name WAN-to-DMZ rule 1 state established enable`
* `set firewall name WAN-to-DMZ rule 1 state related enable`
### DMZ-to-WAN
* `set firewall name DMZ-to-WAN default-action drop`
* `set firewall name WAN-to-DMZ enable-default-log`
* `set zone-policy zone WAN from DMZ firewall name DMZ-to-WAN`
* `set firewall name DMZ-to-WAN rule 1 action accept`
* `set firewall name DMZ-to-WAN rule 1 description "Allow established HTTP back from DMZ to WAN"`
* `set firewall name DMZ-to-WAN rule 1 state established enable`
* `set firewall name DMZ-to-WAN rule 999 action accept`
* `set firewall name DMZ-to-WAN rule 999 description "TEMPORARY RULE FOR SOFTWARE UPDATES"`
* `set firewall name DMZ-to-WAN rule 999 source address 172.16.50.5`
### LAN-to-DMZ
* `set firewall name LAN-to-DMZ default-action drop`
* `set firewall name LAN-to-DMZ enable-default-log`
* `set zone-policy zone DMZ from LAN firewall name LAN-to-DMZ`
* `set firewall name LAN-to-DMZ rule 1 action accept`
* `set firewall name LAN-to-DMZ rule 1 description "allow established connection with wazuh back from LAN to DMZ"`
* `set firewall name LAN-to-DMZ rule 1 state established enable`
* `set firewall name LAN-to-DMZ rule 10 action accept`
* `set firewall name LAN-to-DMZ rule 10 description "Allow LAN to browse web01"`
* `set firewall name LAN-to-DMZ rule 10 destination address "172.16.50.3"`
* `set firewall name LAN-to-DMZ rule 10 port 80`
* `set firewall name LAN-to-DMZ rule 10 protocol tcp`
* `set firewall name LAN-to-DMZ rule 20 action accept`
* `set firewall name LAN-to-DMZ rule 20 description "allow ssh from mgmt to DMZ"`
* `set firewall name LAN-to-DMZ rule 20 source address 172.16.150.10`
* `set firewall name LAN-to-DMZ rule 20 destination port 22`
* `set firewall name LAN-to-DMZ rule 20 protocol tcp`
* `set firewall name LAN-to-DMZ rule 15 action accept`
* `set firewall name LAN-to-DMZ rule 15 description "Allow DNS from LAN to DMZ"`
* `set firewall name LAN-to-DMZ rule 15 destination port 53`
* `set firewall name LAN-to-DMZ rule 15 protocol udp`
### DMZ-to-LAN
* `set firewall name DMZ-to-LAN default-action drop`
* `set firewall name DMZ-to-LAN enable-default-log`
* `set zone-policy zone LAN from DMZ firewall name DMZ-to-LAN`
* `set firewall name DMZ-to-LAN rule 10 action accept`
* `set firewall name DMZ-to-LAN rule 10 description "wazuh agent communications with wazuh server"`
* `set firewall name DMZ-to-LAN rule 10 destination address 172.16.200.10`
* `set firewall name DMZ-to-LAN rule 10 destination port 1514-1515`
* `set firewall name DMZ-to-LAN rule 10 protocol tcp`
* `set firewall name DMZ-to-LAN rule 1 action accept`
* `set firewall name DMZ-to-LAN rule 1 description "allow established connections"`
* `set firewall name DMZ-to-LAN rule 1 state established enable`
### LAN-to-WAN
* `set firewall name LAN-to-WAN default-action drop`
* `set firewall name LAN-to-WAN enable-default-log`
* `set firewall name LAN-to-WAN rule 1 action accept`
* `set firewall name LAN-to-WAN rule 10 action accept`
* `set firewall name LAN-to-WAN rule 10 description "Allow outbound internet traffic"`
* `set firewall name LAN-to-WAN rule 10 source address 172.16.150.0/24`
* `set firewall name LAN-to-WAN rule 10 protocol all`
### WAN-to-LAN
* `set firewall name WAN-to-LAN default-action drop`
* `set firewall name WAN-to-LAN enable-default-log`
* `set zone-policy zone LAN from WAN firewall name WAN-to-LAN`
* `set firewall name WAN-to-LAN rule 1 action accept`
### RIP
* `set protocols rip interface eth2`
* `set protocols rip network 172.16.50.0/29`
### HTTP rules
* `set http source rule 10 description "Allow HTTP from WAN to DMZ"`
## FW-MGMT
### Set interfaces
* `set interfaces ethernet eth0 description SEC350-LAN`
* `set interfaces ethernet eth1 description SEC350-MGMT`
* `set interfaces ethernet eth0 address 172.16.150.3/24`
* `set interfaces ethernet eth1 address 172.16.200.2/28`
* `set protocols static route 0.0.0.0/0 next hop 172.16.150.2`
* `set system name-server 172.16.150.2`
### RIP
* `set protocols rip interface eth0`
* `set protocols rip network 172.16.200.0/28`
### DNS
* `set service dns forwarding listen-address 172.16.200.2`
* `set service dns forwarding allow-from 172.16.200.0/28`
### Zone policy
* `set zone-policy zone LAN interface eth0`
* `set zone-policy zone MGMT interface eth1`
### LAN-to-MGMT
* `set firewall name LAN-to-MGMT default-action drop`
* `set firewall name LAN-to-MGMT enable-default-log`
* `set zone-policy zone MGMT from LAN firewall name LAN-to-MGMT`
* `set firewall name LAN-to-MGMT rule 1 action accept`
* `set firewall name LAN-to-MGMT rule 1 description "allow established connections"`
* `set firewall name LAN-to-MGMT rule 1 state established enable`
* `set firewall name LAN-to-MGMT rule 10 action accept`
* `set firewall name LAN-to-MGMT rule 10 description "allow tcp from LAN to Wazuh"`
* `set firewall name LAN-to-MGMT rule 10 destination address 172.16.200.10`
* `set firewall name LAN-to-MGMT rule 10 destination port 1514-1515`
* `set firewall name LAN-to-MGMT rule 10 protocol tcp`
* `set firewall name LAN-to-MGMT rule 11 action accept`
* `set firewall name LAN-to-MGMT rule 11 description "allow connections from mgmt01 to wazuh"`
* `set firewall name LAN-to-MGMT rule 11 source address 172.16.150.10`
* `set firewall name LAN-to-MGMT rule 11 destination address 172.16.200.10`
* `set firewall name LAN-to-MGMT rule 11 destination port 443`
* `set firewall name LAN-to-MGMT rule 11 protocol tcp`
* `set firewall name LAN-to-MGMT rule 12 action accept`
* `set firewall name LAN-to-MGMT rule 12 description "allow ssh connections from mgmt01 to wazuh"`
* `set firewall name LAN-to-MGMT rule 12 source address 172.16.150.10`
* `set firewall name LAN-to-MGMT rule 12 destination address 172.16.150.10`
* `set firewall name LAN-to-MGMT rule 12 destination port 22`
* `set firewall name LAN-to-MGMT rule 12 protocol tcp`
### MGMT-to-LAN
* `set firewall name MGMT-to-LAN default-action drop`
* `set firewall name MGMT-to-LAN enable-default-log`
* `set zone-policy zone LAN from MGMT firewall name MGMT-to-LAN`
* `set firewall name MGMT-to-LAN rule 1 action accept`
* `set firewall name MGMT-to-LAN rule 1 description "allow established connections"`
* `set firewall name MGMT-to-LAN rule 1 state established enable`
* `set firewall name MGMT-to-LAN rule 10 action accept`
* `set firewall name MGMT-to-LAN rule 10 description "all connections from MGMT to LAN"`
* `set firewall name MGMT-to-LAN rule 10 destination address 172.16.150.0/24`
* `set firewall name MGMT-to-LAN rule 11 action accept`
* `set firewall name MGMT-to-LAN rule 11 description "all connections from MGMT to DMZ"`
* `set firewall name MGMT-to-LAN rule 11 destination address 172.16.50.0/29`