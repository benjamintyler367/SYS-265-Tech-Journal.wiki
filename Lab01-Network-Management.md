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