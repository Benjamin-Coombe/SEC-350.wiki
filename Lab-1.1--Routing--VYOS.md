To start editing in VYOS you need to type the `configure` command, this tells the console that the following commands are to change configuration. After all wanted configs are changed use the `commit` command to commit the changes to the config file. Finally use the `save` command to actually save the config changes to memory. Using the `exit` command removes the user from the configuration interface

* `set system host-name` sets the host name of the system to whatever follows it
* `show interfaces` shows all active ethernet interfaces
* `delete interfaces ethernet *** address DHCP` deletes the DHCP configuration on the given interface that replaces the stars
* `set interfaces ethernet *** description SEC350-WAN` 
* `set interfaces ethernet ethX address IPADDRESS/MASK` sets the given interface with the given IP address and subnet mask
* `set protocols static route IP 0.0.0.0/0 next-hop IP address` this sets the default gateway and the DNS
