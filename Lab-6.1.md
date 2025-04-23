## Summary
We need to make a nat destination rule. On edge, run `set nat destination rule 10 description "port forwarding to nginx"`, `set nat destination rule 10 destination port 80`, `set nat destination rule 10 inbound-interface eth0`, `set nat destination rule 10 protocol tcp`, `set nat destination rule 10 translation address 172.16.50.3`, `set nat destination rule 10 translation port 80`. We also need to go to jump and set hostname, change champuser password, set IP to 172.16.50.4/29, and put it on the DMZ network. All of this is already done, moving along. 

## Troubleshooting
Due to some curse or misfortune (perhaps I struck down an albatross or smashed a mirror while walking under a ladder), I've never been able to use the curl command, still working on that. (The more I look, the more it seems as though nothing is able to connect other than pings)

## Commands
route print displays routing table on Windows