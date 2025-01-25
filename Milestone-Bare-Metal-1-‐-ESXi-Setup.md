# Documentation
## Installing ESXi
* Created bootable ISO on usb stick, plugged it into my supermicro and proceeded with the ESXi install through virtual console

![image](https://github.com/user-attachments/assets/d8f8de24-edf0-4081-8cb9-968232ee78dd)

* Set my network settings as shown below

![image](https://github.com/user-attachments/assets/8982570d-8e56-41c8-b039-743a2568aafa)

## vSphere Environment
### Adding second datastore
* My supermicro has a second storage device so I cleared it and added it as a new VMFS datastore

![image](https://github.com/user-attachments/assets/8f6eebdb-45fc-47c5-a267-989f8d6d983a)

* Created a new standard virtual switch called 480-WAN and created a new port group for it as well

![image](https://github.com/user-attachments/assets/02978c09-1897-4f3a-83fc-4b48dfc370ad)

![image](https://github.com/user-attachments/assets/2b0cefa9-4a0d-4017-aff9-88c43b15fbbc)

### Creating Base VMS 
* I downloaded all of the necessary ISOs needed so far and created a folder in my datastore for them

![image](https://github.com/user-attachments/assets/f770ee83-b41b-4c16-8b96-06817a4c5742)

* Moved on to creating pfsense base VM

![image](https://github.com/user-attachments/assets/749d5274-cdef-4e54-a1ed-e0b4b8edf59d)

* Went through install, created GPT root partition, powered down and removed cdrom. Took snapshot

![image](https://github.com/user-attachments/assets/359d087b-ef0a-4bff-afb2-825d9deed479)

* Decided to make vyos base VM next as it is needed for my prod VM 480-fw

![image](https://github.com/user-attachments/assets/75921bc1-7abe-4cdd-bad8-b475041d8172)

* Went through the basic image install, rebooted, then deleted any hw-id

![image](https://github.com/user-attachments/assets/7079fde7-189d-4132-9ea6-5956aa50115d)

* Powered down, removed cdrom, took base snapshot

![image](https://github.com/user-attachments/assets/efbbab3f-d849-4445-952e-4f2a5b3085e4)

### Creating Production VMs
### 480-fw
* Created 480-fw with the following settings 

![image](https://github.com/user-attachments/assets/d78034ad-5495-472b-8d56-1c02bdee892a)

* Went through vyos install then assigned interface IPs

![image](https://github.com/user-attachments/assets/163b6faf-89b6-4b43-8439-37efd1330704)

* Created static route to navigate traffic to Freeman gateway

![image](https://github.com/user-attachments/assets/db30e916-034a-417b-ae38-7455ceba69c3)

* Set DNS settings

![image](https://github.com/user-attachments/assets/d5a1a5a1-1c20-46e3-89a4-f3712c8088d0)

* Created NAT source rule

![image](https://github.com/user-attachments/assets/1c16f0f8-65ac-4c74-bf41-6530863a994a)

### xubuntu-wan
* Created VM with the following settings

![image](https://github.com/user-attachments/assets/41f878b3-66ed-429f-8abf-e30e7ac741b5)

* Started install setting hostname to `xubuntu-wan` and my sudo user

![image](https://github.com/user-attachments/assets/28c3b21a-9941-467d-9612-fed2a5b164f0)

* Set IP, DNS, and Gateway

![image](https://github.com/user-attachments/assets/9137bad8-492c-47b5-8fa4-29a39aaaca46)

# Deliverables
## from xubuntu-wan tracepath to champlain.edu with 4 hops, print out the IP address as well (see switches in video)

![image](https://github.com/user-attachments/assets/ebba9979-7a3a-4f20-88a3-bd813c6d1d71)

## Named xubuntu-wan administrative user

![image](https://github.com/user-attachments/assets/82f819f9-385c-455c-bb07-f523d9b07dcc)

## Your IP is 10.0.17.100

![image](https://github.com/user-attachments/assets/f8ab6f2f-87cd-4bcd-a93b-e9bc7e406fd2)

## browse to or curl champlain.edu 

![image](https://github.com/user-attachments/assets/8f1e694a-c77f-4118-8b0c-ba7916da501a)

# Demo Video 
## [SYS480 - Milestone 1](https://drive.google.com/file/d/1uJQO24Hxe17nCHFPNS4E0Trba2-6Fb7g/view?usp=drive_link)