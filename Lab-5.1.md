## Configuration


## Summary
We first need to make sure WAN-to-DMZ firewall allows established connections. `set firewall name WAN-to-DMZ rule 1 action accept` `set firewall name WAN-to-DMZ rule 1 description "Allow established connections"` `set firewall name WAN-to-DMZ rule 1 state established enable`. Now on DMZ-to-WAN, we set up a temporary rule to allow updates, which we will disable when not needed. `set firewall name DMZ-to-WAN rule 99 action accept` `set firewall name DMZ-to-WAN rule 99 description "TEMPORARY RULE FOR SOFTWARE UPDATES"` `set firewall name DMZ-to-WAN rule 99 source address 172.16.50.3`

On Web01, we need to install a lot of things. For this, we run `sudo yum install mod_security mod_security_crs php php-common php-opcache php-cli php-gd php-curl php-mysqlnd -y`