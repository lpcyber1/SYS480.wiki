# Create a Rocky 9 and Ubuntu 24.04 Base VM 
* Downloaded a Rocky 9.5 iso and created the base VM with the sealer script with a deployer account

![image](https://github.com/user-attachments/assets/a1c51f86-81c4-4fb1-8436-e64ca728fc2c)

![image](https://github.com/user-attachments/assets/5b4738fe-f2ae-495e-ace9-6ab442358e31)

# DHCP on fw-blue1 and a static (or dynamic) route on 480-fw
* Command to create static route on 480-fw `set protocol static route 10.0.5.0/24 next-hop 10.0.5.2`

![image](https://github.com/user-attachments/assets/d5d566d0-1b35-40f9-bbde-bc60e47200df)

* Wrote a playbook to create the dhcp config on blue1-fw and ran it

![image](https://github.com/user-attachments/assets/d2dba23a-cad9-4be0-9356-8c2982d1d185)

![image](https://github.com/user-attachments/assets/9e20ccf5-1863-4f04-b963-ee671b616482)

![image](https://github.com/user-attachments/assets/d574aa7f-e051-4ec2-9f37-dab4d857084f)

# Post Provisioning Rocky-1-3 with Ansible




# Post Provisioning Ubuntu 1-2 with Ansible
