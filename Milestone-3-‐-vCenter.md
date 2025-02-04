# vCenter Install
## Downloading VCSA ISO
* I downloaded the VCSA from the cybershare then copied it over to my ISO folder in my datastore

![image](https://github.com/user-attachments/assets/759b11ad-cb5d-4a63-977e-4d91ccb4bc47)

## vCenter Setup

* Mounted the VCSA to my DC1 VM because the xubuntu VM was throwing errors I couldn't fix

![image](https://github.com/user-attachments/assets/b6d416ea-b43a-48cb-8fe9-982d28e7f4cd)

* I ran the installer from file explorer with the following settings (some screenshots show xubuntu still because I didn't realize it didn't work until after the fact but the options would still be the same)

![image](https://github.com/user-attachments/assets/d8696e51-6b01-425a-b87e-66268d297d7d)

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

* 