> ls: cannot access /var/log/remote-syslog/: No such file or directory
This means that the directory /var/log/remote-syslog/ does not exist on log01.
 
> This can happen due to one of the following reasons:
rsyslog is not correctly processing incoming logs and therefore not dynamically creating the directory.
Incorrect configuration in 03-sec350.conf, preventing logs from being stored in /var/log/remote-syslog/.
Permissions issue preventing rsyslog from writing logs.
Logs are not being received from web01 , so the directory is never created.

> Verify if /var/log/remote-syslog/ Exists
ls -ld /var/log/remote-syslog

> If the directory does not exist, create it manually:
sudo mkdir -p /var/log/remote-syslog
sudo chown syslog:adm /var/log/remote-syslog
sudo chmod 755 /var/log/remote-syslog
sudo systemctl restart rsyslog

> Verify 03-sec350.conf Configuration
sudo nano /etc/rsyslog.d/03-sec350.conf

> module(load="imudp")
input(type="imudp" port="514" ruleset="RemoteDevice")

> template(name="DynFile" type="string"
         string="/var/log/remote-syslog/%HOSTNAME%/%PROGRAMNAME%.log")

> ruleset(name="RemoteDevice") {
    action(type="omfile" dynaFile="DynFile")
> }

> sudo systemctl restart rsyslog

> Verify That rsyslog is Running and Listening on UDP 514
sudo systemctl status rsyslog
sudo netstat -tulnp | grep 514

> Send a Test Log from web01
logger -n 172.16.50.5 -P 514 -t test "Test log from web01"

> Expected Output on log01:
sudo tail -f /var/log/messages

> Check Firewall Rules on log01 & web01
sudo firewall-cmd --list-all
sudo firewall-cmd --permanent --add-port=514/udp
sudo firewall-cmd --reload

> Send another test log from web01:
logger -n 172.16.50.5 -P 514 "Final test log from web01"
ls -l /var/log/remote-syslog/
sudo tail -f /var/log/remote-syslog/web01/*.log

> sudo useradd -r -s /usr/sbin/nologin -g adm syslog
sudo chown -R syslog:adm /var/log/remote-syslog
sudo chmod -R 755 /var/log/remote-syslog
sudo systemctl restart rsyslog

(Copied from Professor's email)