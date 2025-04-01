# BlueX Networking
* Code for creating a new VSwitch and Port Group

![image](https://github.com/user-attachments/assets/5279e3c2-fd7d-4937-bcee-2e1cc7718d38)

* Used the function to create BLUE-LAN network

![image](https://github.com/user-attachments/assets/02cc0893-8f7e-488b-bae0-747bbc97daeb)

# blueX-fw and more utility functions
* Used cloning function to create blue1-fw

![image](https://github.com/user-attachments/assets/a236ac5e-f236-4b41-b696-9f6d01cbc859)

* Used powering on function to start it 

![image](https://github.com/user-attachments/assets/b9a9da26-f4ed-4730-ab88-a444a6e3f752)

![image](https://github.com/user-attachments/assets/eaa7bbf5-255c-42fd-a75a-386db4e2003e)

* Code for setting network

![image](https://github.com/user-attachments/assets/5e7b8baa-2d3e-4b4d-86db-dc515fb19fb3)

* Used the function to change the blue1-fw network

![image](https://github.com/user-attachments/assets/899a3d72-ee26-48d0-bda7-19d9af8adbef)

# Ansible Ping
* Installed Ansible 

![image](https://github.com/user-attachments/assets/b16ab4ed-4d4b-49ab-9f23-de01bcd28863)

![image](https://github.com/user-attachments/assets/95971dd1-c04a-47ab-be73-2ad74e462aef)

* Created inventory file

![image](https://github.com/user-attachments/assets/85f6555f-2762-454f-bcf7-c9f446de725d)

* Able to ping all hosts

![image](https://github.com/user-attachments/assets/6b7fd231-31c5-4f6d-aa1b-baf4a3461cb1)

![image](https://github.com/user-attachments/assets/7a67abdf-0fd4-4b44-aff0-3af95f4e771d)

![image](https://github.com/user-attachments/assets/3d4655df-69f2-4391-9a86-379923545e5c)

# Vyos Configurations
## blue1-fw configuration 
* First, in order to install open-vm-tools (VMWare tools) I needed to add the Debian package repository with 

`echo "deb http://deb.debian.org/debian bookworm main contrib non-free" | sudo tee /etc/apt/sources.list.d/debian.list`

* Next, I did the bare minimum to allow myself to resolve DNS and get internet. 

![image](https://github.com/user-attachments/assets/a503db18-41a1-4cc8-9ebc-91b3e609abc2)

![image](https://github.com/user-attachments/assets/8c85fc68-9bc2-4677-a894-56ac56bd6b98)

* Set the ssh listen-address to accept any

![image](https://github.com/user-attachments/assets/d87f3d65-8716-4fc8-ad6e-a4fc671709e8)

* Here is me running my `Get-IP` function prior to running the ansible playbook

![image](https://github.com/user-attachments/assets/35e6ad54-f2cc-4916-9edd-59971914da7c)

* Snapshot just in case

![image](https://github.com/user-attachments/assets/ef8e9315-52a3-498f-aea7-a0c701a6e413)

* Here I have run the playbook (It says it fails to leave and shutdown because the connection is broken by the reboot command)

![image](https://github.com/user-attachments/assets/e96eb653-0d5c-46c2-825f-8a63006e9828)

![image](https://github.com/user-attachments/assets/4ff4a9f4-c2de-4ce5-bc96-b2dc9bcb6a2d)

* Output of `Get-IP` post Ansible playbook

![image](https://github.com/user-attachments/assets/da5a649c-4d77-4064-ae54-a787d0efcb91)

# [Demo Video](https://drive.google.com/file/d/1QoPPW49-BGs9aLhQMZqsOcIx0IXfg3pR/view?usp=sharing)
