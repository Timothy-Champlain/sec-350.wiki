First step, new network adapter configurations for the new boxes (edge replaces FW-01, nginx replaces web, traveler replaces RW, DHCP doesn't replace anything and it's on LAN). For the sake of simplicity, DHCP will receive the IP 172.16.150.15. Follow the general stuff in [Firewall Configs](https://github.com/Timothy-Champlain/sec-350/wiki/Firewall-configs) while we go through this. The only things not to do yet are the firewall rules for each specific wan-lan etc. 

When configuring the ubuntu nginx server, I used [this](https://github.com/Timothy-Champlain/sec-350/wiki/Configuring-a-netplan-sucks.-Let's-do-something-about-that) for the config file, changing the LAN stuff to DMZ of course. 

Because traveler02 is a windows machine, we'll use the configurations steps found in [this old lab](https://github.com/Timothy-Champlain/SYS-255--SEC-260/wiki/SYS255-Lab01) but we have to name this traveler-tim because my full name is too many characters -_-

Curl isn't working at the moment and I don't know how to fix it, putting a pin in that.

Also jump is on DMZ now, and Wazuh is supposed to be log.

Can't get connections from mgmt network to outside