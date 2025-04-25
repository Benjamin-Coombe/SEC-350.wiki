To get workstation able to join the domain you have to change dhcp.conf on the dhcp server to point to the mgmt02 system.


The commands that I used for this lab to open the firewall for domain work and DNS
``` set firewall name LAN-to-MGMT rule 14 action 'accept'
set firewall name LAN-to-MGMT rule 14 description 'allow active direcory to MGMT tcp'
set firewall name LAN-to-MGMT rule 14 destination port '53,88,135,137,139,389,445,464,636,3268-3269,5722,9389,49152-65535'
set firewall name LAN-to-MGMT rule 14 protocol 'tcp'

set firewall name LAN-to-MGMT rule 15 action 'accept'
set firewall name LAN-to-MGMT rule 15 description 'allow active directory to MGMT udp'
set firewall name LAN-to-MGMT rule 15 destination port '53,88,123,137-138,389,445,464,49152-65535'
set firewall name LAN-to-MGMT rule 15 protocol 'udp'
```


