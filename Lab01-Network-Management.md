# Lab overview

In this lab, we are going to configure SNMP services on fw01, web01 and ad01.  We are going to configure a network monitoring system called nmon01, where we will query our systems for SNMP properties.

# Steps

## Configure web01

1. Use nmtui and set the hostname

2. Edit the internet connection in nmtui and make it look like this:

![image](https://github.com/user-attachments/assets/5df35638-19c7-4a6c-831c-221c3947c3d7)

3. Change the password of the root account. 

## Configure firewall for SNMP 

1. Go on wks01 and access the firewall at 10.0.5.2

2. Access SNMP under services. 

3. Configure it to the following:

![image](https://github.com/user-attachments/assets/0e1bf78d-f63d-414c-9bfa-3ce9eb6d65e2)

4. SNMP will be automatically restarted. 

## Configure nmon01

1. Change hostname and root password

2. Make your networking config this:

![image](https://github.com/user-attachments/assets/9df8438c-4d32-4699-a2ca-9c97b5e5eea8)

3. Disable root login: go into /etc/ssh/sshd_config and disable it. 

4. Create a new named sudo user:

`adduser benjamin`

`passwd benjamin`

`usermod -aG wheel benjamin`

`su - benjamin`


## Install and Test SNMP Client on nmon01

1. ssh into nmon01 and run `sudo yum install net-snmp-utils`

2. Run `nslookup 10.0.5.2` to see if the firewall is seen by nmon01. 

3. Run `snmpwalk -Os -c SYS265 -v2c fw01-benjamin system` . Not really sure what this does but its a deliverable. If a lot of stuff comes up you're probably good. 


## Install SNMPD (a SNMP Server) on web01

1. ssh into web01 and run `sudo yum install net-snmp-utils net-snmp`

2. Make a copy of /etc/snmp/snmpd.conf as a backup. 

3. Fill it out with the following: 

![image](https://github.com/user-attachments/assets/2bf4864c-c304-4fc5-8aa2-c7e4512e78f3)


4. Get it running and configured 

The following commands should be common sense on what they do.  

`sudo systemctl enable snmpd.service`

`sudo systemctl start snmpd.service`

`sudo systemctl status snmpd.service` (green is good) 

`sudo firewall-cmd --add-port=161/udp --permanent`

`sudo firewall-cmd --reload`

`sudo firewall-cmd --list-ports`

# MAKE A PTR RECORD ON AD, FUCK ACTIVE DIRECTORY BILL GATES A BITCH

## Getting SNMP working on windows 

1. Go into add roles and features and add it. AD01 wants SNMP Service and MGMT01 wants SNMP-Tools Remote Administration Feature. 

## Enabling Remote Management on AD01

1. When you click on computer management for ad01 an error pops up, this is due to firewall not being configured. 

2. Start a remote session on ad01 to fix the firewall issue, use this command: 

![image](https://github.com/user-attachments/assets/9a3bc9f8-f346-4dec-97a2-08f912fe1144)

3. Enter the following firewall command to fix it: 

![image](https://github.com/user-attachments/assets/500b006f-a556-4fd6-8eb5-462fec3003b2)


## SNMP Service on ad01

1. Go back into computer management and go into services and applications > services > SNMP Service. 

2. Go into properties and set to the following:

![image](https://github.com/user-attachments/assets/4373b9e9-1679-4962-9b93-ea96dc222322)

3. Restart the service 


## Capturing packets 

Prerequisite: install tcpdump on web01 `sudo yum install tcpdump`

1. On web01 run tcpdump on port 161 `sudo tcpdump -i any -n -s0 -A udp port 161` . 

-i any: Captures on all interfaces

-n: Don't convert addresses to hostnames

-s0: Capture the entire packet

-A: Print each packet in ASCII format

udp port 161: Filter for UDP traffic on port 161 (SNMP

2. On nmon01 run `snmpwalk -Os -c SYS265 -v2c web01-benjamin system` . 

3. You should see a bunch of stuff pop up on web01 and if you see SYS265 you did it right. 






