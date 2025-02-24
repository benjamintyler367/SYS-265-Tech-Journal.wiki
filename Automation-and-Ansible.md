# Lab Overview 

This lab focuses on automating tasks using Ansible, covering both Linux and Windows environments. You'll start by setting up your virtual environment, which involves powering down some existing VMs and preparing new ones (controller, ansible1, and ansible2) alongside the existing ad01, fw01, mgmt01, and wks01. You'll configure networking and create necessary Linux accounts with sudo privileges on the controller, ansible1, and ansible2.

The initial tasks involve basic setup, including establishing SSH connectivity between systems, installing Ansible, and configuring passwordless SSH authentication using RSA keypairs. You'll then move on to using Ansible for ad-hoc commands and managing hosts through inventory files, categorizing them by type.

The lab progresses to using Ansible Galaxy to deploy roles, specifically installing webmin on ansible2 and another role on ansible1. Finally, the lab covers Windows automation, including preparing MGMT01 for Ansible by ensuring OpenSSH is running and configuring PowerShell as the default shell. You'll then use Ansible to manage Windows hosts, including installing software using win_chocolatey. The final deliverable is a link to your wiki, which should document the commands used to install Ansible, prepare Linux and Windows hosts, and include your Ansible configuration files and playbooks.

# Lab Steps:

## setting up and networking vms

### ansible1 and ansible2 

1. make a new sudoers account and change the default accounts password, use the following commands: 

![image](https://github.com/user-attachments/assets/1f1ebedd-0f4d-445b-a82e-9a85b6614f5b)

2. change the host name to ansible1-benjamin or ansible2-benjamin in nmtui 

3. change the network config to the following in nmtui, that IP is for asible1, for ansible2 set it to the required IP address. 

![image](https://github.com/user-attachments/assets/41856482-b9db-4e91-8591-ed699d9cbf9c)

### Controller Setup

1. to setup users and groups do the following: 

![image](https://github.com/user-attachments/assets/f3022089-5c8d-49ac-8bbe-3ea3e25577c9)

2. we now need to setup networking, ubuntu is a fake operating system so it does not have nmtui installed so we will need to go and setup networking manually. Run `sudo nano /etc/netplan/00-installer-config.yaml` to get into the file to set it up manually. 

3. type in the following configuration, spacing is important because we are doing this without nmtui.

![image](https://github.com/user-attachments/assets/078cf170-5e35-4f9e-bbf1-4488f96bbadd)


4. I do not know how to change my hostname manually on ubuntu, and frankly I do not want to learn. So install nmtui using `sudo apt install network manager` and then change your hostname by running `nmtui` and using the change hostname button. change yoru hostname to controller-benjamin. 









