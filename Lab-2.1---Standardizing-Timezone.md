## Debian Based systems:
Edit the rsyslog.conf file with the command `sudo nano /etc/rsyslog.conf`

Comment out the line that is underlined below

![Pasted-image-20240331184015](https://github.com/user-attachments/assets/99c65468-1e0c-47cc-9e61-676e44ab7734)

after commenting out that line and saving the file restart the rsyslog.service with the command `sudo systemctl restart rsyslog.service`

after the restart to test if the change is working properly use the command `logger -t test whattimeisit2` following that use the command `sudo cat /var/log/syslog | grep whattimeisit`

## Redhat based:
Edit the rsyslog.conf file `sudo nano /etc/rsyslog.conf`

Comment out the underlined line

![Pasted-image-20240331184035](https://github.com/user-attachments/assets/3c341815-7ec0-43e5-8504-760dceb0f2ed)

restart rsyslog.service with the following command `sudo systemctl restart rsyslog.service`

test the service by using the commands `logger -t test timeonweb01` followed by `sudo cat /var/log/messages | grep timeonweb01`