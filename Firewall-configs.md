## FW-01
* `set nat source rule description "NAT FROM DMZ to WAN"`
* `set nat source rule 10 outbound-interface eth0`
* `set nat source rule 10 source address 172.16.50.0/29` (DMZ network)
* `set nat source rule 10 translation address masquerade`

* `set service dns forwarding listen-address 172.16.50.2`
* `set service dns forwarding allow-from 172.16.50.0/29`
* `set service dns forwarding system`

* `set system syslog host 172.16.50.5 facility authpriv level info`