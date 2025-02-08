# Updates
## Management Console
* Browse to vcenter port 5480, select the `updates` tab then select `Stage and Install`

![image](https://github.com/user-attachments/assets/7e718853-4832-4d78-a0d6-8c6ad8584357)

* Accept the terms, I still don't join CEIP, and click that you have a backup vCenter (We don't but it doesn't matter). Ignore any of the pre check results

![image](https://github.com/user-attachments/assets/3403206b-c69a-4864-9732-6b25933d435d)

# SSO Integration
## Join vCenter to Domain
* Sign into your vcenter server, and browse to the `Administration` tab

![image](https://github.com/user-attachments/assets/a729e407-35b8-4e44-b040-2f41d0211f34)

* At the bottom, browse to `Configuration` then select `Active Directory Domain`

![image](https://github.com/user-attachments/assets/d8801441-6594-4215-91fa-f1c9639b578f)

* Select `Join AD` then enter your domain name, and a domain admins credentials then select `Join`

![image](https://github.com/user-attachments/assets/557eaca1-25d5-45c1-bea3-3e48984e347d)

* Your vCenter server needs to restart, open the VM console for it. Then select `f12` to restart it

![image](https://github.com/user-attachments/assets/10ad9d8e-1ed1-41a4-8fbf-f2b8007cefab)

* Enter the root password then select `f11`

![image](https://github.com/user-attachments/assets/b9f11a0a-87b4-44ff-ac57-708d75ccb486)

* Browse back to the `Administration` and SSO `Configuration` tab, then click `Identity Sources` then `Add` 

![image](https://github.com/user-attachments/assets/23d4a66f-363f-48ff-9e02-869ba2120bc1)

* Also, click on `Users and Groups` then click on `Administrators` and `Edit`

![image](https://github.com/user-attachments/assets/e907fe62-fa1c-45b4-8362-de2212544a72)

* Switch the domain to your Windows domain, then search for either a group or user you want to add to the vCenter Administrators group. When done click `Save`

![image](https://github.com/user-attachments/assets/b2d62189-9dfe-403e-9e03-a6579e4e4ed4)

* Finally, sign in with your domain admin account

![image](https://github.com/user-attachments/assets/59aed5e3-dbda-44a1-abc6-6c4b4aa7d527)


# Deliverables
## Deliverable 1
### Your current vCenter summary page including version (your’s should show an 8.X version that proves you completed an update)


### Summary page that shows active licensing

![image](https://github.com/user-attachments/assets/400beb91-13cb-4877-aaa3-0b993d5ee4fc)

## Deliverable 2
### Shows you are signed into a named administrator

![image](https://github.com/user-attachments/assets/9e69d7e6-63e8-4755-a184-3a62e9e0f9f1)

## Video
### [Demo Video](https://drive.google.com/file/d/1lOnz260rEpEWIGAoCFaDhaF_dV4qf0A1/view?usp=sharing)

