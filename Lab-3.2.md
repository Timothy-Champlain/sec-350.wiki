## Configuration
No new configurations this time.

## Summary
We need to install wazuh onto our Wazuh (Jump) box. Run `curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a -i`. Save the password that is created into a password manager or a sticky note or something, then login to wazuh on mgmt01. To create a new group, click on the arrow next to Wazuh in the top left, select management, groups. Add new group, and we'll name this one Linux. New, go back to the menu from the arrow, click agents. We'll deploy a new Red Hat/CentOS agent, version CentOS6 or higher, x86_64 architecture, 172.16.200.10 server address, assign to Linux group. Under step 6, you'll get the command to install and enroll the agent, and to start the agent. Run those commands in web-01. 

For testing purposes, lets ssh into web01 from mgmt01, but with an invalid user. We can go into agents, select the agent, and check security events, in which you'll see the failed logins.