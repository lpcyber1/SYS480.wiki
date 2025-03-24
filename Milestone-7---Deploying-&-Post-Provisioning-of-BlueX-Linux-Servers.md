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

# Post Provisioning Rocky-1-3 with Ansible




# Post Provisioning Ubuntu 1-2 with Ansible
