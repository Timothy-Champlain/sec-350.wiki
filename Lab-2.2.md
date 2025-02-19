## Configuration
Set MGMT-01 to LAN

## Summary
Like with RW, I updated my password and made a new sudo user for myself, then changed the hostname and rebooted. I ran into some issues with the IP configuration, refer to [[Configuring a netplan sucks. Let's do something about that]]. We still don't have connection to the outside, so we skipped the remote desktop thing (not relevant to the rest of the lab) and moved onto Log-01. In /etc/rsyslog.conf, we commented out the lines under UDP syslog reception and TCP syslog reception. From the /etc/rsyslog.d folder, we run a sudo wget for [this config file](https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf) which dynamically creates and names files based on hostname, date, and process name. Restart rsyslog, and after [much troubleshooting and testing](https://github.com/Timothy-Champlain/sec-350/wiki/troubleshooting-from-lab-2.2-to-get-rsyslog-working), `ls -lR --color /var/log/remote-syslog/` finally works, and I can read my logs. 

On web01, we need to change the file /etc/rsyslog.d/sec350.conf to add the line `authpriv.* @172.16.50.5` to the bottom. Restart rsyslog. From RW, ssh into web01 and intentionally fail the password a few times. Then go into mgmt01 and ssh into log01, and `sudo cat /var/log/remote-syslog/web01-timothy/sshd.log`. The failed login should be there.

In FW01, run `set system syslog host 172.16.50.5 facility authpriv level info`, then commit and save. Log out and then log back in. Make sure you make a mistake logging into FW-01 via SSH from mgmt01 (or completely forget the password for 5 minutes like I did). We need to install tree on log. 
![image](https://github.com/user-attachments/assets/c75462cc-b9b5-42bb-a3ff-25a62900a9d3)

Anyways, go ssh into log from mgmt, go to `/var/log/remote-syslog/` run `tree .`, run `cat /var/log/remote-syslog/fw01-timothy/sshd.log`

## Commands