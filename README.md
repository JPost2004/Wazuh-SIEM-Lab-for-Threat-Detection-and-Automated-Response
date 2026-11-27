# Wazuh-SIEM-Lab-for-Threat-Detection-and-Automated-Response
This System Information and Event Management lab uses Wazuh to monitor Windows and Ubuntu endpoints. The Wazuh dashboard tracks failed logins and account changes, while custom rules flag Windows Guest account activation and automatically block the source IP after repeated failed SSH logins.

# Setup Wazuh server and enable archives
Install VMware Workstation and download ubuntu ISO
1. go to broadcom.com and download VMware Workstation Pro
2. run the installer, then open VMware Workstation Pro
3. go to ubuntu.com and download ubuntu server ISO (i used ubuntu server 24.04)
4. create the ubuntu server VM and make sure to enable SSH. This will be the wazuh server

Install Wazuh and open the dashboard
1.  SSH into the ubuntu server
2.  open wazuh.com > Install Wazuh > QuickStart > copy paste the install command into the ssh session
3.  open the wazuh dashboard in a browser using the ip address
   
Enable archives in Wazuh
1. In the Ubuntu SSH session, switch to root
2. enter ls -la /ver/ossec 
3. enter cd /var/ossec/etc
4. enter ls and look for ossec.conf file
5. use any text editor to edit ossec.conf file (i used nano)
6. change logall and logall_json from no to yes and save
7. restart the wazuh manager by entering systemctl restart wazuh-manager.service
8. enter cd /etc/filebeat/
9. enter ls -la and look for filebeat.yml file
10. use text editor to edit filebeat.yml
11. look for filebeat.modules and change the archives from false to true and save
12. restart filebeat by entering systemctl restart filebeat.service

Show archives in the dashboard
1. Open the dashboard menu > Dashboard Management > Index patterns > Create index pattern.
2. Enter wazuh-archives in the search bar and it should match 1 source of wazuh-archives-4.x
3. Choose next step > Choose timestamp as the time field > create the index pattern.
4. Open Explore > Discover > Select wazuh-archives from the dropdown to see archived events.
