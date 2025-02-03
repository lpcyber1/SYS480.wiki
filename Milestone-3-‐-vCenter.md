# vCenter Install
## Downloading VCSA ISO
* I downloaded the VCSA from the cybershare then copied it over to my ISO folder in my datastore

![image](https://github.com/user-attachments/assets/759b11ad-cb5d-4a63-977e-4d91ccb4bc47)

## vCenter Setup
* Made sure I had proper DNS settings on xubuntu-wan (had to ad `10.0.17.4` to `/etc/resolv.conf` to get it to resolv properly)

![image](https://github.com/user-attachments/assets/95660265-0554-4d6d-b218-1248e3499463)

* Mounted the VCSA to xubuntu-wan

![image](https://github.com/user-attachments/assets/946b9e9c-aa3b-4f27-a5b7-b45ede38751f)

* I was having a lot of errors due to the one below trying to run the installer

![image](https://github.com/user-attachments/assets/b3681d52-f350-4f00-8252-42c476edc569)

* I found this [resource](https://github.com/getcursor/cursor/issues/1683) helped (I think) by running `sysctl -w kernel.apparmor_restrict_unprivileged_userns=0` and `sudo systemctl restart apparmor.service`. I finally ran the `./installer`

![image](https://github.com/user-attachments/assets/685b003d-e64a-465f-820d-7a94f95b927b)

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

* Ready to finish stage 1, click finish

![image](https://github.com/user-attachments/assets/4521a9e1-b532-4706-a4ac-05b7d8219d17)

* 