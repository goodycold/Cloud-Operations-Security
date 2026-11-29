Case study: An operations team must manage a Linux workload and define a restricted administrative path.
They will maintain a simulated VM inventory, test NSG-style rules, and administer a real localhost HTTP
service on Linux.


ADMINISTRATION FROM PARROT OS THROUGH SSH

<img width="1456" height="889" alt="AdobeExpressPhotos_c95ad6cc90df4efbb1293ac98146264e_CopyEdited" src="https://github.com/user-attachments/assets/97a8f9dd-c4d1-4908-a144-7811dcb5053b" />

A. VM lifecycle and inventory
Create vm-demo

python3 azlocal.py vm create vm-demo --group rg-icdfa-lab --size B1s

<img width="1983" height="277" alt="AdobeExpressPhotos_112eecfec0f24f3ba95d6dd87a2f6f9b_CopyEdited" src="https://github.com/user-attachments/assets/9a132029-e2cc-4a7b-8dc1-b7a113ddf0f0" />

Start vm-demo
python3 azlocal.py vm start vm-demo

<img width="1539" height="275" alt="AdobeExpressPhotos_8a432a2bcc604402a591366243089a60_CopyEdited" src="https://github.com/user-attachments/assets/7510df37-06c1-49e5-9c5b-4a60aa665b4d" />

List simulated VMs
python3 azlocal.py vm list

<img width="1318" height="284" alt="AdobeExpressPhotos_2fc3aa0ed3f54b9e94f73e424f05440c_CopyEdited" src="https://github.com/user-attachments/assets/5b350876-64f6-46f3-8c17-6360bf26df70" />

Expected observation: the VM record shows a running state. 


B. Network Security Group decision testing

Create nsg-demo

python3 azlocal.py nsg create nsg-demo --group rg-icdfa-lab

<img width="2001" height="211" alt="AdobeExpressPhotos_ed8200543eb448759d3e3bf0242f9d62_CopyEdited" src="https://github.com/user-attachments/assets/aad46600-38dd-497e-ad6b-c5fc95f92981" />

Allow SSH from the private subnet
python3 azlocal.py nsg rule nsg-demo --source 192.168.56.0/24 --port 22 --decision allow --priority 100

<img width="2425" height="391" alt="AdobeExpressPhotos_4c0e6ac270d74717b4e21c44defe6b94_CopyEdited" src="https://github.com/user-attachments/assets/3129225e-80b0-44e7-9e84-9aa30b833a4d" />

Test source 192.168.56.20
python3 azlocal.py nsg test nsg-demo --source 192.168.56.20 --port 22

<img width="2311" height="356" alt="AdobeExpressPhotos_069d42feeffd4d0c9cd570a209714587_CopyEdited" src="https://github.com/user-attachments/assets/379daab1-09c9-4fa7-a27e-3204353f90a2" />


Test source 203.0.113.20

python3 azlocal.py nsg test nsg-demo --source 203.0.113.20 --port 22

<img width="2140" height="243" alt="AdobeExpressPhotos_17d6e91be0004770a1a66c0546a75f75_CopyEdited" src="https://github.com/user-attachments/assets/aa2b45b1-d887-49f9-aebd-90f34305d13b" />

Record the results:
Source IP       	Expected decision
192.168.56.20   	Allowed
203.0.113.20    	Denied

C. Deliberate insecure rule and remediation

Allow SSH from any IPv4 address

python3 azlocal.py nsg rule nsg-demo --source 0.0.0.0/0 --port 22 --decision allow --priority 200

<img width="2545" height="552" alt="AdobeExpressPhotos_d09e2bc509134299bd12454bc430ef2c_CopyEdited" src="https://github.com/user-attachments/assets/a2a0fc0d-131f-40bc-a2b6-619645f566cc" />
Purpose: Creates a broad SSH access rule that permits traffic from any IPv4 address.


Check policy findings

python3 azlocal.py policy

<img width="1389" height="350" alt="AdobeExpressPhotos_ba5f29debc4f4f98b316f89b56cb442b_CopyEdited" src="https://github.com/user-attachments/assets/f8897121-4c94-414f-b2d9-5f98c7fa2b21" />


Remove the insecure rule
python3 azlocal.py nsg remove nsg-demo --priority 200

<img width="1697" height="392" alt="AdobeExpressPhotos_e4aa79b8cb0546fc878bd0e0720d9c12_CopyEdited" src="https://github.com/user-attachments/assets/4b4b0c8d-38b1-47d9-851f-9ca310f524cf" />


Recheck the security policy
python3 azlocal.py policy

<img width="1881" height="211" alt="AdobeExpressPhotos_2a00e637ac1e45bc82a117e23a9ac34b_CopyEdited" src="https://github.com/user-attachments/assets/42a8f73f-b776-4173-9af9-2820ba9a7f05" />

Purpose: Checks whether the overly broad SSH exposure finding has disappeared.

Security observation: The original restricted SSH rule remains in place. The simulator evaluates policy configuration; it does not modify Ubuntu's actual firewall.

D. Operate a real Linux application

ON UBUNTU SERVER 
python3 scripts/health_service.py --port 8088

<img width="1577" height="560" alt="AdobeExpressPhotos_5fff9f2fd17d41d1b353984fb51c22ab_CopyEdited" src="https://github.com/user-attachments/assets/3a03ecbe-c13b-4a01-8d2d-116933db4972" />

ON PARROT 
ssh -L 8088:127.0.0.1:8088 vboxuser@192.168.254.26

curl http://127.0.0.1:8088/health 

<img width="2545" height="730" alt="AdobeExpressPhotos_41578d704e244129adc37db5ac7dfd71_CopyEdited" src="https://github.com/user-attachments/assets/54e5ae3f-c747-4dc1-aef6-64032064da70" />


