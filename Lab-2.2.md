## Configuration
Set MGMT-01 to LAN

## Summary
Like with RW, I updated my password and made a new sudo user for myself, then changed the hostname and rebooted. I ran into some issues with the IP configuration, refer to [[Configuring a netplan sucks. Let's do something about that]]. We still don't have connection to the outside, so we skipped the remote desktop thing (not relevant to the rest of the lab) and moved onto Log-01. In /etc/rsyslog.conf, we commented out the lines under UDP syslog reception and TCP syslog reception. From the /etc/rsyslog.d folder, we run a sudo wget for [this config file](https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf) which dynamically creates and names files based on hostname, date, and process name. Restart rsyslog, and after [much troubleshooting and testing](https://github.com/Timothy-Champlain/sec-350/wiki/troubleshooting-from-lab-2.2-to-get-rsyslog-working), `ls -lR --color /var/log/remote-syslog/` finally works, and I can read my logs. 

## Commands