## Wazuh a logging and security application was the focus of this lab.

### Host Installation
To install the host version of Wazuh we ran following command `curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a -i` in our case we had to add the `-i` flag, that ignores the hardware requirement, as the systems that were being used did not have enough resources. In my case the download took some time so this was the longest part. When everything is installed your admin username and password will pop up in the command line **Keep track of them**. The username should be admin, the password is a random string of characters, if lost are extremely hard to recover.

### Adding a group
Logging into your Wazah server is simple, type in the IP address of the server into a browser on a system on the same network. After logging in our next step was to create a group, to do so click on the drop down arrow next to Wazuh in the top right, next click on manegment and it should be under administration. To add a group click on the _Add new group_ button in the top right, type the name and click save, that's all.

### Adding an agent
Next click on the drop down menu again and click on the agents button this brings you to the agents tab to add an agent click on the button deploy new agent it should be on the right side of the screen. You will then be prompted to answer a few questions about your agent computer's operating system, all of these questions are creating a "custom" command suited to your agent system in our case it is the following command `sudo WAZUH_MANAGER='172.16.200.10' WAZUH_AGENT_GROUP='Linux' yum install https://packages.wazuh.com/4.x/yum/wazuh-agent-4.3.11-1.x86_64.rpm` After the command is run and everything is situated you need to start the Wazuh agent with the following commands `sudo systemctl daemon-reload` `sudo systemctl enable wazuh-agent` `sudo systemctl start wazuh-agent` The agent will be running now if everything was done correctly. The agent should now be visible on the web host that we accessed earlier

#### Where are logs stored
Logs are stored on the agent systems under the file `/var/log/secure` using the `cat` command on this file and reading through the response shows the same logs that the Wazuh web host shows just in command line format.
