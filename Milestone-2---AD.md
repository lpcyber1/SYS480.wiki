# AD Base VM Setup
## Creating the VM
* Created the VM with the following settings

![image](https://github.com/user-attachments/assets/22eed304-3b65-46d2-90cd-d0ca564119ff)

* Going through initial install, selecting desktop experience

![image](https://github.com/user-attachments/assets/eaa50c83-c5f0-4eaf-bbf2-4c0410e0b445)

* Entered audit mode with `ctrl shift f3`

* Opened an administrator powershell terminal and entered `sconfig` to install updates and tweak settings (Manual Updates/Timezone)

![image](https://github.com/user-attachments/assets/002a6327-2c9c-48f1-b45f-8367cf8b8783)

## Installing VMware Tools
* After the updates, I moved on to installing VMware Tools. I mounted the installer through the ESXi Host Client and ran it. 

![image](https://github.com/user-attachments/assets/a19a7d05-23de-406b-ad17-1df9b1f941fc)

* I also ran `sudo apt install open-vm-tools-desktop` then `sudo reboot` to install VMware tools on my xubuntu-wan VM. 

## SysPrep and unattend file
* First, I ran the commands from the file listed in the lab document to install other important features like ssh and configuring the proper settings.

![image](https://github.com/user-attachments/assets/5994da1d-786b-483e-b3de-aea5bbaa0dca)

* Generated an autounattend.xml file then ran the sysprep tool to generalize the system and sysprep it. After it shutdown, I removed cdrom and took base snapshot.

![image](https://github.com/user-attachments/assets/62d59169-1e38-4334-9468-76fbe24f5758)

# DC1 Setup
## Network Settings
* Set the IP, gateway, and DNS settings as follows. Moved on to ssh from Xubuntu-WAN for AD.

![image](https://github.com/user-attachments/assets/9c12088f-4820-4825-96cf-3a4bd9665a46)

## AD Setup
* Used xubuntu-wan to ssh in, to first add AD I followed [Installing AD DS by Using Windows PowerShell](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/deploy/install-active-directory-domain-services--level-100-#BKMK_Params) and [Active Directory PS Module](https://learn.microsoft.com/en-us/powershell/scripting/learn/ps101/03-discovering-objects?view=powershell-5.1#active-directory) for resources on the following commands

![image](https://github.com/user-attachments/assets/5c5374b3-98df-468e-9948-4f03846eb1b5)

* Then ran this command to create my domain's forest

![image](https://github.com/user-attachments/assets/ef994f97-729f-4ad3-98ee-864ea60eaa9f)

* Created a DNS Primary zone 

![image](https://github.com/user-attachments/assets/f2b688f2-ec0a-41d7-91a8-c60fa06adbc8)

* Added DNS next

![image](https://github.com/user-attachments/assets/ca59b163-09a4-43dc-a9e6-68c20d9c031d)

* Created my Domain Admin account next

![image](https://github.com/user-attachments/assets/fcebd27d-cb72-4fe2-9633-f5b30026406c)

* Ran the following commands to create A records with PTR 

![image](https://github.com/user-attachments/assets/ca567b0c-0549-4682-abb0-6bd391893a88)

* Followed [this](https://tsplus.net/how-to-enable-remote-desktop-on-windows-server-2022/) for how to enable rdp

![image](https://github.com/user-attachments/assets/4ad4d5bf-22e9-4e31-8a03-49f592daa572)

## DHCP
* Installed DHCP

![image](https://github.com/user-attachments/assets/ee325bed-e377-468b-b418-c2a6ef09ddd9)

* Created the scope with the commands below adding the scope settings for DNS server, gateway, and domain name

![image](https://github.com/user-attachments/assets/49ba6e02-f739-4a1a-9cdc-5ac1662426dd)


## Deliverable
### [Milestone 2 - AD](https://drive.google.com/file/d/1lBMnItyOYhuVKYL8-ppME4szq-x-Rjms/view?usp=sharing)