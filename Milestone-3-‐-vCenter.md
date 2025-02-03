# vCenter Install
## Downloading VCSA ISO
* I downloaded the VCSA from the cybershare then copied it over to my ISO folder in my datastore

![image](https://github.com/user-attachments/assets/759b11ad-cb5d-4a63-977e-4d91ccb4bc47)

## vCenter Setup
* Made sure I had proper DNS settings on xubuntu-wan (had to ad `10.0.17.4` to `/etc/resolv.conf` to get it to resolv properly)

![image](https://github.com/user-attachments/assets/95660265-0554-4d6d-b218-1248e3499463)

* Mounted the VCSA to xubuntu-wan

![image](https://github.com/user-attachments/assets/946b9e9c-aa3b-4f27-a5b7-b45ede38751f)

* After a lot of troubles, I had to copy over the 