# Setup
## PowerCLI, Powershell, and VS Code setup
* Install Git

![image](https://github.com/user-attachments/assets/46e99e14-a513-4379-882f-55c70b1672c5)

* Install Powershell and VS Code

![image](https://github.com/user-attachments/assets/cf1975d7-1c93-4b5f-8976-6573b615fb1c)

![image](https://github.com/user-attachments/assets/362aac64-8271-4bac-8f44-e2ab2b930f11)

* Install PowerCLI

![image](https://github.com/user-attachments/assets/94ad71f6-083d-4766-847d-3a91cef6ab5c)

* Configure PowerCLI

![image](https://github.com/user-attachments/assets/f88a4d8d-eb0f-4982-80e2-d68730b24471)

## Ansible Setup
* Install Ansible 

![image](https://github.com/user-attachments/assets/cea66f36-8124-4afd-b1ef-1452dd2ddf33)

* Install dependencies

![image](https://github.com/user-attachments/assets/f745c736-a89a-472f-a330-bb8a9cc54c13)

* Create a deployer user that will be used for ssh into all machines and add them to the sudo group

![image](https://github.com/user-attachments/assets/5d6df818-2d46-4b74-8270-12772b2273e1)

* Added deployer user in my domain to Domain Admins group

![image](https://github.com/user-attachments/assets/53c30300-9fc9-4daa-a3c1-fc30abe9a7b9)

* Created inventory file and tested connection to DC1-Liam

![image](https://github.com/user-attachments/assets/4b8e3fe0-47da-4b4c-9787-5916fb364e6b)

## Base VM Setup
### Xubuntu Base
* Created Xubuntu base vm, thin provision of course

![image](https://github.com/user-attachments/assets/8cbb6ee2-f3d2-4e73-b461-dc5a75e5dc82)

* Went through the installer

![image](https://github.com/user-attachments/assets/20d54004-e919-47cd-b243-484c2796d0f8)

* Set deployer account password and hostname

![image](https://github.com/user-attachments/assets/ad31bd02-0a9a-499d-ad02-d45aea2956e8)

* Finished install

![image](https://github.com/user-attachments/assets/b927dd83-9141-4589-bf6f-c6fc7d60baef)

* Ran sealer script

![image](https://github.com/user-attachments/assets/9edadb14-2587-411f-b6c8-ebcfa1ab438a)

* Shut down VM with `sudo shutdown -h now`, then took snapshot named `Base`

![image](https://github.com/user-attachments/assets/8364bd15-5b03-4e61-94da-9c6795b438b6)

### Vyos Base
* Created base VM

![image](https://github.com/user-attachments/assets/e4d268a2-955a-4cd1-9260-21ccaf96af53)

* Went through basic image install, rebooted, then deleted any hw-id

![image](https://github.com/user-attachments/assets/8d088f45-67be-4110-9e10-d7a4d0d31967)

* Powered down, removed cdrom, took `Base` snapshot

![image](https://github.com/user-attachments/assets/507e5f84-bd3b-4af6-922f-d4488d01a641)

### DC Base
* Used a little menu script I wrote to create the inital temp VM 

![image](https://github.com/user-attachments/assets/b3ea181f-45f1-4f1e-8ec2-5e86bd3fe607)

![image](https://github.com/user-attachments/assets/0b1a8f7a-9619-4281-8e30-d70244223e59)

![image](https://github.com/user-attachments/assets/975a10f3-ee36-48d6-8b98-557e80c54dfa)

* Created a full clone to be used as my Windows Server 2022 base VM

![image](https://github.com/user-attachments/assets/2563f35d-984e-4c60-ac9f-7d90edf6b0f6)

* Deleted the temp VM

![image](https://github.com/user-attachments/assets/98f9db1d-23a2-438a-9b32-1dabc308da11)

* Took Base snapshot for DC base VM

![image](https://github.com/user-attachments/assets/c94d8ef0-5598-40fe-94a5-55a6b3644f27)

# Deliverables
## Technical Deliverables
### Show the extracted base VMs from vyos, dc1, and ubuntu.  Show the code you used to perform that extraction with a sample run.

![image](https://github.com/user-attachments/assets/b45cc698-2b78-47c2-94f6-4cb995664db1)

![image](https://github.com/user-attachments/assets/248f6897-ab52-4707-9e8e-843c5f0a3770)

![image](https://github.com/user-attachments/assets/39a0e2e8-44c0-4fe6-b990-f24ccd63d368)

### Show the running linked clones. It should pick up a DHCP ip address on 480-WAN

![image](https://github.com/user-attachments/assets/6b2827f3-4068-4162-9502-9816328d2f47)

![image](https://github.com/user-attachments/assets/b5ad4d06-cdc0-4665-9075-2fddcbaa36e3)

![image](https://github.com/user-attachments/assets/105c5d3d-0ce1-4c38-b019-9a9171431478)

## [Milestone Proof](https://drive.google.com/file/d/1rwOxrXMoll1sLRBAP5l9N2blfG_5wdJU/view?usp=sharing)