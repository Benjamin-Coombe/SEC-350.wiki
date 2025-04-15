### Netplan
Due to the jump system being the repurposed log server that ran on CENTOS I used NMTUI to configure any networking. For a [Basic NetPlan ](https://github.com/Benjamin-Coombe/SYS-265-Final-Project/blob/main/00-network-manager-all.yaml) configuration click on the provided link above, fill in all of the information as needed

### Port Forwarding
On your vyos machine enter in the following commands, do not forget to enter config mode as well as committing and saving
```
# Add new NAT Destination Rule
set nat destination rule 15 description SSH->JUMP
set nat destination rule 15 destination port 22
set nat destination rule 15 inbound-interface eth0
set nat destination rule 15 protocol tcp
set nat destination rule 15 translation address 172.16.50.4
set nat destination rule 15 translation port 22

# Add new WAN-to-DMZ Firewall Rule to allow SSH into Jump
set firewall name WAN-to-DMZ rule 15 action accept
set firewall name WAN-to-DMZ rule 15 description "Allow SSH from WAN to Jump"
set firewall name WAN-to-DMZ rule 15 destination address 172.16.50.4
set firewall name WAN-to-DMZ rule 15 destination port 22
set firewall name WAN-to-DMZ rule 15 protocol tcp
```


### Passwordless User
```
sudo adduser benjamin-jump

sudo passwd -l benjamin-jump

# Switch to normal user acct and add and authorize SSH Keys 
mkdir -p ~/.ssh
chmod 700 ~/.ssh
touch ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys

echo "<paste-PUB-SSH-Key-Info-Here>" >> /home/benjamin/.ssh/authorized_keys
exit
```

### Wazuh
We have done Wazuh many times before so here is a link to my Wazuh focused tech journal [Link](https://github.com/Benjamin-Coombe/SEC-350/wiki/Lab-3.2---Wazuh)
