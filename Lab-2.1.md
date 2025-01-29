## Configuration
We're using our RW, Web, and Log we set up last week

## Summary
### Deliverable 1
We need to make sure all our devices are on the same timezone to prevent future issues. In the file `/etc/rsyslog.conf`, we need to find and comment out the line `$ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat`. Save the file, and then `sudo systemctl restart rsyslog`. The test we're running is `logger -t test whattimeisit` `sudo cat /var/log/syslog | grep whattimeisit`. This is where I ran into my first issue. /var/log/syslog doesn't exist. I reverted the snapshot, spent two hours stuck trying to fix network connection on RW, and then when I got back to this it just worked and I'm about to lose my McMarbles. 

### Deliverable 2
Do literally the same thing on Web01, looking for the same kind of default timestamp line

### Deliverable 3
Log literally already had the change to the config file

## Commands