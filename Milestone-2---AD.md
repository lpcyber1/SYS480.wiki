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

![image](https://github.com/user-attachments/assets/caef2394-3401-4111-8251-79fbacb7c691)

![image](https://github.com/user-attachments/assets/a19a7d05-23de-406b-ad17-1df9b1f941fc)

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
* Used xubuntu-wan to ssh in.