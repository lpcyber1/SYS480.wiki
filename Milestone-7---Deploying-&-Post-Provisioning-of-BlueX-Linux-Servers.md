# Create a Rocky 9 and Ubuntu 24.04 Base VM 
* Downloaded a Rocky 9.5 iso and created the base VM with the sealer script with a deployer account

![image](https://github.com/user-attachments/assets/a1c51f86-81c4-4fb1-8436-e64ca728fc2c)

![image](https://github.com/user-attachments/assets/5b4738fe-f2ae-495e-ace9-6ab442358e31)

# DHCP on fw-blue1 and a static (or dynamic) route on 480-fw
* Command to create static route on 480-fw `set protocol static route 10.0.5.0/24 next-hop 10.0.17.200`

![image](https://github.com/user-attachments/assets/ed008085-aef7-4d2e-a2b3-b800490128d0)

* Wrote a playbook to create the dhcp config on blue1-fw and ran it

![image](https://github.com/user-attachments/assets/636da047-1eb5-4dd6-8589-6408e635d6d5)

![image](https://github.com/user-attachments/assets/9e20ccf5-1863-4f04-b963-ee671b616482)

![image](https://github.com/user-attachments/assets/7f94be51-99ad-41ad-9811-3beb90d948db)

# Setting up the Rocky and Ubuntu VMs
* Used my 480-utils module to create the 3 clones Rocky1, Rocky2, and Rocky3

![image](https://github.com/user-attachments/assets/498cda35-5a2c-4f87-8f8f-3bee0c2545f2)

* Used my 480-utils module to create the 2 clones Ubuntu1 and Ubuntu2

![image](https://github.com/user-attachments/assets/87d61fdb-a0bd-446f-9fc2-906c93cb8720)

![image](https://github.com/user-attachments/assets/4702a5de-bbf5-49ef-8f0a-e37a01987074)

* Used PowerCLI to turn them all on and put them on the Blue network



# Post Provisioning Rocky-1-3 with Ansible
