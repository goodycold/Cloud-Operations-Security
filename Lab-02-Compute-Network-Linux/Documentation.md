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




