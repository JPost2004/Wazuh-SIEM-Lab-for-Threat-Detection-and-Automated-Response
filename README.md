# Wazuh-SIEM-Lab-for-Threat-Detection-and-Automated-Response
This System Information and Event Management lab uses Wazuh to monitor Windows and Ubuntu agents. The Wazuh dashboard tracks failed logins and account changes, while custom rules flag Windows Guest account activation and automatically block the source IP after repeated failed SSH logins.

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
1. in the Ubuntu SSH session, switch to root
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
1. open the dashboard menu > Dashboard Management > Index patterns > Create index pattern.
2. enter wazuh-archives in the search bar and it should match 1 source of wazuh-archives-4.x
3. choose next step > Choose timestamp as the time field > create the index pattern.
4. open Explore > Discover > Select wazuh-archives from the dropdown to see archived events.

# Set up Windows and Ubuntu agents and install Sysmon on them
Download Windows ISO and install VM's
1. download windows 10 ISO from microsoft.com
2. create windows 10 VM and make it a offline account
3. create another ubuntu server VM with SSH installed

Install the Windows agent
1. in Wazuh, select deploy new agent then MSI in the windows box
2. enter your ip from the windows VM and enter the agent name
3. open powershell as a administrator in the windows VM and copy paste the install command from wazuh
4. copy paste the start command from wazuh into powershell
5. click back to agent list and you should see the windows agent

Install the Ubuntu agent
1. click deploy new agent then DEB amd64 in the linux box
2. SSH into the ubuntu agent
3. copy paste the install command from wazuh
4. copy paste the start command from wazuh
5. click back to agent list to see ubuntu agent<img width="1919" height="939" alt="Wazuh Agents Setup" src="https://github.com/user-attachments/assets/2147ab2e-a48a-4d56-a525-f799a35ed23e" />


Install Sysmon on Windows
1. in the windows VM, open a browser and search sysmon microsoft
2. click the learn.microsoft link and download sysmon
3. download a sysmon configuration (i used https://github.com/olafhartong/sysmon-modular)
4. extract sysmon file and drop the sysmon configuration into the extracted sysmon folder
5. copy the file path and go to it in powershell
6. install sysmon using the config file downloaded (my command was .\Sysmon.exe -i .\sysmonconfig.xml)
7. open notepad as administrator and open the ossec.conf file
8. create a new log analysis setting by copying and pasting a existing one and pointing it at sysmon (did this by opening event viewer, going to application and services, microsoft, windows, sysmon, open the log and copy the name, paste the name between the location pointers)
9. save and restart wazuh in services

Install Sysmon on Linux
1. 
