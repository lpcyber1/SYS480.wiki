# Create a new function in 480-utils that can set a static ip of for windows systems using the Invoke-VMScript powercli function
* Added the new function

![image](https://github.com/user-attachments/assets/bc6c2360-29ba-4fcf-8de0-bc6bcbef23d4)

# Server Core Linked Clone & Static IP
## Server Core Base VM
* Created Base VM 

![image](https://github.com/user-attachments/assets/1a68ca8a-e9c5-4a5e-a6ed-6a6881ca38f5)

* After sysprep and VMWare Tools install, powered down and took base snapshot

![image](https://github.com/user-attachments/assets/ca897461-9e82-486d-b6d2-e72835e11d6d)

## Creating blue1-dc
* Used 480-utils to create the linked clone, set the network, and power it on

![image](https://github.com/user-attachments/assets/7543f7f9-9f7f-4abc-a40b-b85b39381901)

* Set the IP 

![image](https://github.com/user-attachments/assets/212ec919-3b59-4138-840b-9cd317f840f5)

# ADDS Deployment over Ansible
* Sucessfull playbook run

![image](https://github.com/user-attachments/assets/91292a06-c472-4ece-9dfb-e5b1b71b19df)

# [Demo Video](https://drive.google.com/file/d/1nTIa85Bk7QxHgkExO3pBtYjnF41o-avz/view?usp=sharing)

# [Playbooks](https://github.com/lpcyber1/SYS480/tree/main/Playbooks/Milestone-9)

# [Code](https://github.com/lpcyber1/SYS480/tree/main/Modules)
