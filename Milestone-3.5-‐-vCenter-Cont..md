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

* 
