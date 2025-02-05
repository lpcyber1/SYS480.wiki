# vCenter Install
## Downloading VCSA ISO
* I downloaded the VCSA from the cybershare then copied it over to my ISO folder in my datastore

![image](https://github.com/user-attachments/assets/759b11ad-cb5d-4a63-977e-4d91ccb4bc47)

## vCenter Setup

* Mounted the VCSA to my DC1 VM because the xubuntu VM was throwing errors I couldn't fix

![image](https://github.com/user-attachments/assets/b6d416ea-b43a-48cb-8fe9-982d28e7f4cd)

* I ran the installer from file explorer with the following settings (some screenshots show xubuntu still because I didn't realize it didn't work until after the fact but the options would still be the same)

![image](https://github.com/user-attachments/assets/d8696e51-6b01-425a-b87e-66268d297d7d)

## Part1

* From here, select `Install`, `Next`, check box to agree

![image](https://github.com/user-attachments/assets/29152b52-10d2-46ee-b11b-0506f4b3086a)

* Entered the vCenter Server deployment settings

![image](https://github.com/user-attachments/assets/c467a210-2ba0-42c6-84e6-4447a1f5c95f)

* Click `Accept`

![image](https://github.com/user-attachments/assets/2dc9a3be-417f-437a-a409-9c1e3d7e49eb)

* Set up vCenter Server VM

![image](https://github.com/user-attachments/assets/3211445b-26e9-45f9-8052-bddc33db9c16)

* Select `tiny` deployment size

![image](https://github.com/user-attachments/assets/204428b9-86db-43a0-94ab-3ffc4ea4fbb3)

* I selected the datastore where I store all of my VMs and made sure to enable thin disk mode

![image](https://github.com/user-attachments/assets/1c786963-1a80-4533-8129-e9879a550663)

* Configured network settings

![image](https://github.com/user-attachments/assets/6e889acd-8efb-461b-98ba-23ea291aaa76)

* Ready to finish stage 1, click finish and monitor the progress bar

![image](https://github.com/user-attachments/assets/4521a9e1-b532-4706-a4ac-05b7d8219d17)

![image](https://github.com/user-attachments/assets/e6936c0f-874b-4807-8f01-5153135d45bd)

## Part 2
* Clicked `Next`

![image](https://github.com/user-attachments/assets/eed04691-bf9c-4a5a-8faa-152b0d2d6285)

* Selected to sync time with a server and entered the following option

![image](https://github.com/user-attachments/assets/78c64ff8-3f0b-41c0-99cf-afca90d8e2b5)

* Created my local domain and set the administrator password

![image](https://github.com/user-attachments/assets/81baee9d-25c3-4352-8596-2fe37cd1010e)

* I clicked do not participate in CEIP and then finish

![image](https://github.com/user-attachments/assets/963e0c18-ff85-4758-a53c-8b9ffdeb3947)

![image](https://github.com/user-attachments/assets/bec5fd24-502f-4220-892e-1090c8d4e46d)

* Browse to the url or IP of the instance after the stage 2 install is complete

![image](https://github.com/user-attachments/assets/0bd43a39-8882-4403-ad1d-e86218445a64)

* Select you vcenter instance and then click `Actions` then click `New Datacenter`

![image](https://github.com/user-attachments/assets/e68acb3f-8599-474f-80b7-b4c0d8128890)

* Called it the name of my super

![image](https://github.com/user-attachments/assets/f764bda5-5aa1-45e0-baf4-26237a67ae6e)

* Click on the new datacenter then click `Add Host`, entered the name of my super that resolves to its IP

![image](https://github.com/user-attachments/assets/04b3ff38-6f2b-4359-9fbd-bb142e696ee1)

* Entered the root user and password to authenticate

![image](https://github.com/user-attachments/assets/2b81e965-6467-4cb1-bd2a-ab45a763b28e)

* Here is a summary that it was able to connect and discover my VMs

![image](https://github.com/user-attachments/assets/79571b87-5fcc-49b9-b3cb-8d4dbe08486c)

* Found a license on github that worked so I assigned it

![image](https://github.com/user-attachments/assets/68ce0adc-c9ff-4dbf-8aec-f29d595d5831)

* Here is the rest of the options I selected 

![image](https://github.com/user-attachments/assets/84ae6114-7389-476c-9a03-45aa1397f4d8)

![image](https://github.com/user-attachments/assets/7a75673b-3e23-4265-9252-8b10515dbaf4)

![image](https://github.com/user-attachments/assets/d7ad892a-3fe5-4317-bec3-7109741869b8)

![image](https://github.com/user-attachments/assets/0404518b-32f8-45ce-be90-4760224db117)

* Browsed to the management console to stage and install updates

![image](https://github.com/user-attachments/assets/6d12a882-8203-49af-9c56-dbdb88b73002)

# Deliverable
## [Milestone 3 - vCenter](https://drive.google.com/file/d/1yyh971gKOztTu_v35XzViEpmP5qkOHww/view?usp=sharing)