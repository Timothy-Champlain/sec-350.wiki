## Configuration
No new configs here either, but take snapshots of everything.

## Summary
Verify the following: rw01 can ping web01 via its static route, rw01 can browse to web01, wks01 can browse web01, wks01 can browse wazuh, and web01 can ping wazuh. We need to do some additional configuration for FW01, in configure, `run set zone-policy zone WAN interface eth0`, and do the same thing for DMZ on eth1 and LAN on eth2. Commit and save. `set firewall name WAN-to-DMZ default-action drop` `set firewall name DMZ-to-WAN default-action drop` `set firewall name WAN-to-DMZ enable-default-log` `set firewall name DMZ-to-WAN enable-default-log` `set zone-policy zone WAN from DMZ firewall name DMZ-to-WAN` `set zone-policy zone DMZ from WAN firewall name WAN-to-DMZ` `commit` `save`. 