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

![image](https://github.com/user-attachments/assets/080d0fae-7436-4f0f-b29f-aa4d67fab597)

### Controller Setup

1. to setup users and groups do the following, do this for your named account and deployer account: 

![image](https://github.com/user-attachments/assets/882146ab-0baf-4210-9b58-6e516d6ea42e)

2. we now need to setup networking, ubuntu is a fake operating system so it does not have nmtui installed so we will need to go and setup networking manually. Run `sudo nano /etc/netplan/00-installer-config.yaml` to get into the file to set it up manually. 

3. type in the following configuration, spacing is important because we are doing this without nmtui.

![image](https://github.com/user-attachments/assets/3551ffa2-6eae-489f-82e4-55ba4b29c861)

4. change the hostname of the machine: `sudo hostnamectl set-hostname controller-benjamin`

5. I added all 3 machines to the forward and reverse lookup zones.

## Install Ansible 

1. sudo apt install ansible sshpass python3-paramiko

2. create the file /etc/sudoers.d/sys265 on all systems and add this to it: 

![image](https://github.com/user-attachments/assets/fe2670db-2d16-4ed0-b81f-6b9bc82d205e)

## password-less login 

1. on controller make sure youre in the deployer account

2. run `ssh-keygen -t rsa -b 4096`

3. run `ssh-copy-id deployer@ansible1`

4. run `ssh-copy-id deployer@ansible2`

5. run `eval $(ssh-agent)`

6. run `ssh-add -t <number_listed_above>`

7. `ssh deployer@ansible1-benjamin`

## Getting webmin running

1. edit the inventory.txt file so that ansible2 is in the webmin group. do this by adding [webmin] above ansible2

2. run `ansible-galaxy install semuadmin.webin -p roles/`

3. make the file webmin.yml under roles

4. make it look like this:

![image](https://github.com/user-attachments/assets/989ab670-4916-4e84-815e-15280babb5bc)

5. go into `roles/semuadmin.webmin/tasks/webmin.yml` and change this like to Rocky

![image](https://github.com/user-attachments/assets/f0956931-525d-4cad-8fcc-21e384927fbe)

6. run `ansible-playbook -i inventory.txt roles/webmin.yml`

7. go into your ansible2 box and restart the firewall using the follwoing commands: 

![image](https://github.com/user-attachments/assets/833edcf2-3862-4404-b6b7-4018a850732f)

8. access webmin through the browser. 



## Deliverable 11 wasnt workng even after all the provided fixes heres the fix i used

![image](https://github.com/user-attachments/assets/e3aba6f3-2a8b-4acd-bc37-5ec55bd617aa)



