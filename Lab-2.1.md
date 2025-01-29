## Configuration
We're using our RW Lab we set up last week

## Summary
### Deliverable 1
We need to make sure all our devices are on the same timezone to prevent future issues. In the file `/etc/rsyslog.conf`, we need to find and comment out the line `$ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat`. Save the file, and then `sudo systemctl restart rsyslog`. The test we're running is `logger -t test whattimeisit` `sudo cat /var/log/syslog | grep whattimeisit`. This is where I ran into my first issue. /var/log/syslog doesn't exist.  

## Commands