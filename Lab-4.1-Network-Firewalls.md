#### Issues encountered 
At the beginning of this lab you have to make sure things can connect to Wazuh, this is something that I was not able to do for quite some time due to an unknow issue. To remedy this I attempted to restart the manager which did not work. To correctly remedy this issue you have to run the commands `sudo systemctl start wazuh-dashboard` and `sudo systemctl start wazuh-indexer`

Remember to type everything correctly in vyos as one faulty command can make it so committing the configurations becomes not valid.


***
[FW01 Configs](https://github.com/Benjamin-Coombe/SEC-350/blob/main/FW01%20Configs.txt)

[FW-MGMT-01 configs](https://github.com/Benjamin-Coombe/SEC-350/blob/main/FW-MGMT01%20configs.txt)

***
#### Commands
To show all vyos configuration you can run the command `show configuration` outside of configuration mode

To assign a zone to an interface use the command `﻿set zone-policy zone NAME interface INTERFACE`

Assigning a default action is as such `set firewall name NAME-to-NAME default-action drop/accept/continue`

`set firewall name NAME-to-NAME enable-default-log` sets logging for that zone

`set zone-policy zone NAME from NAME firewall name NAME-to-NAME` is another used command
***

##### Rules
`set firewall name NAME1-to-NAME2 rule NUMBER` is the first part of many of the commands used in this lab after this command you can add many flags, including but not limited to the following

 `description` "Description of rule" this adds a description to the created firewall rule.

 `action accept/deny` this is how to define what the rule does accept vs deny traffic.

 `destination address/port` this is how you define specific ports or addresses to be allowed to pass through or to be blocked you can add more in one line by adding commas. 

`protocol (ie) tcp` allows you to specify protocols like TCP and UDP it has to be in lowercase.

 `state established enable` allows traffic from established connections to pass through while blocking others.




