# Lab Overview

This lab exercise focuses on utilizing Active Directory Group Policy Objects (GPOs) to streamline software deployment within a domain environment. The initial task involves setting up the Active Directory structure by creating Organizational Units (OUs) and populating them with user and workstation objects. A key aspect of this setup is leveraging PowerShell to automate OU creation, deletion, and object movement, providing practical experience in managing AD through scripting.

The core of the lab revolves around deploying software, specifically Putty, using GPOs. This involves creating a network share to host the software installation package, configuring a GPO to assign the package for installation, and linking the GPO to the designated OU. The process highlights the steps necessary to ensure that targeted computers automatically receive and install the software upon policy update and system restart.

Finally, the lab emphasizes verification and documentation. Students are required to demonstrate the successful software deployment through Event Viewer logs, both via the GUI and PowerShell. This reinforces the importance of monitoring and auditing software deployments to confirm success and troubleshoot any issues. Additionally, students must document their PowerShell commands, challenges encountered, and solutions found in a tech journal, promoting knowledge sharing and problem-solving skills.

# Lab Steps 

## Prepare an OU, user & workstation

1. Make a test out called: Test OU. and drag wks01 and your domain user account into it. 

2. Use the following powershell commands in ad01 to make an new OU, get the objects inside of the test OU into it and then delete the test OU. 

`New-ADOrganizationalUnit -Name 'Software Deploy' -ProtectedFromAccidentalDeletion $FALSE`

`Move-ADobject 'CN=benjamin tyler,OU=Test OU,DC=benjamin,DC=local' -TargetPath 'OU=Software Deploy,DC=benjamin,DC=local'`

`Move-ADobject 'CN=WKS01-BENJAMIN,OU=Test OU,DC=benjamin,DC=local' -TargetPath 'OU=Software Deploy,DC=benjamin,DC=local'`

3. I was dumb and made my Test OU deletion protected so run these 3 commands to disable this. 

`Get-ADOrganizationalUnit -Identity "OU=Test OU,DC=benjamin,DC=local" -Properties ProtectedFromAccidentalDeletion | Select-Object ProtectedFromAccidentalDeletion`

`Set-ADOrganizationalUnit -Identity "OU=Test OU,DC=benjamin,DC=local" -ProtectedFromAccidentalDeletion $false`

`Remove-ADOrganizationalUnit -Identity "OU=Test OU,DC=benjamin,DC=local" -Recursive -Confirm:$false`

## making the MGMT01 network drive

1. add the file and storage feature to the server. 

2. go into share and add a new share under mgmt01 and name it software. 

3. put the putty msi installer in it

4. I coulnt get it visable under the network tab of file manager but if you just search the file path on wks01 it will simply just work. 

## Deploying putty

1. add the rile group policy management to mgmt01 

2. make a new GPO called Deploy SW

3. edit it 

4. go under this path: 

![image](https://github.com/user-attachments/assets/c2fa7912-4fae-41c1-9807-2334f930b1e5)

5. right click and click new, package

6. type in the file path to the putty msi that is in the network share and add it

7. run `gpupdate /force` on wks01

8. see if putty is installed. 