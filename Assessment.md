First step, new network adapter configurations for the new boxes (edge replaces FW-01, nginx replaces web, traveler replaces RW, DHCP doesn't replace anything and it's on LAN). For the sake of simplicity, DHCP will receive the IP 172.16.150.15. Follow the general stuff in [Firewall Configs](https://github.com/Timothy-Champlain/sec-350/wiki/Firewall-configs) while we go through this. The only things not to do yet are the firewall rules for each specific wan-lan etc. 

When configuring the ubuntu nginx server, I used [this](https://github.com/Timothy-Champlain/sec-350/wiki/Configuring-a-netplan-sucks.-Let's-do-something-about-that) for the config file, changing the LAN stuff to DMZ of course. 

Because traveler02 is a windows machine, we'll use the configurations steps found in [this old lab](https://github.com/Timothy-Champlain/SYS-255--SEC-260/wiki/SYS255-Lab01) but we have to name this traveler-tim because my full name is too many characters -_-

Curl isn't working at the moment and I don't know how to fix it, putting a pin in that.

Also jump is on DMZ now, and Wazuh is supposed to be log. 

New firewall rule on edge that allows ssh from WAN to Jump (on DMZ), destination address is 172.16.50.4, destination port is 22, protocol is tcp.

Can't get connections from mgmt network to outside, tried making temporary firewall rules on mgmt to allow all connections but that didn't help. (turns out I forgot to run systemctl restart network which was the issue on log). I was able to successfully install wazuh on log, but I can't get to the dashboard from anywhere. 

I elected to use Wazuh from jump for the time being. The only hiccup I ran into for that was a missing firewall rule, otherwise setting up the agent on nginx went fine. Delete the old agent with `sudo /var/ossec/bin/manage_agents`

Need to set up DHCP, and here's how: after setting up the netplan (see link above), run `sudo apt install isc-dhcp-server`, then edit `/etc/dhcp/dhcpd.conf` and edit as shown:
![{71EDAF90-D342-42B6-8293-C291CB2E98C5}](https://github.com/user-attachments/assets/f37a324d-8926-409e-a65d-7d02df7ca37c)

Next, edit `/etc/default/isc-dhcp-server` and add ens160 to INTERFACESv4="". `sudo systemctl restart isc-dhcp-server.service`. Add a Wazuh agent to DHCP as well.