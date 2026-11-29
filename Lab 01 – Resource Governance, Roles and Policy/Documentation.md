### Lab 01 – Resource Governance, Roles and Policy
ON UBUNTU SERVER 

Initialise the offline subscription
python3 azlocal.py init

<img width="1803" height="726" alt="AdobeExpressPhotos_42ce156cacf94485bff59a591664f9b4_CopyEdited" src="https://github.com/user-attachments/assets/8c15cd4b-9508-4857-b118-7c1e4c237f68" />


Create the resource group
python3 azlocal.py group create rg-icdfa-lab --owner Student --environment training

<img width="2138" height="865" alt="AdobeExpressPhotos_e700ca9b306747269210f4809c17542e_CopyEdited" src="https://github.com/user-attachments/assets/469ef369-902e-4119-9bc7-d4d7986fe39f" />

List resource groups

python3 azlocal.py group list

<img width="1352" height="363" alt="AdobeExpressPhotos_7fd4b0f3492d4e6993c964f5eb21adc6_CopyEdited" src="https://github.com/user-attachments/assets/697160eb-018d-4a02-acde-e016dc12a41d" />


Assign Reader role
python3 azlocal.py access assign analyst Reader group:rg-icdfa-lab

<img width="1832" height="239" alt="AdobeExpressPhotos_3b311055624e41ab817c48ad59689714_CopyEdited" src="https://github.com/user-attachments/assets/2deef38f-530c-422b-a021-ebe01c7a8f84" />

Check write access
python3 azlocal.py access check analyst write group:rg-icdfa-lab

<img width="2541" height="222" alt="AdobeExpressPhotos_5f3535d29bb149ea8533eba0a3c83437_CopyEdited" src="https://github.com/user-attachments/assets/3eb203fb-8fcf-4d6e-a566-11812ee69557" />

Expected observation: the access check returns permitted = false, and the write attempt is rejected.

Attempt VM creation as the analyst
python3 azlocal.py --actor analyst vm create denied-demo --group rg-icdfa-lab

<img width="2518" height="460" alt="AdobeExpressPhotos_355a752c18b74bc88af9bb8b60243159_CopyEdited" src="https://github.com/user-attachments/assets/14894769-5fe3-4bd0-952e-58c410a0f29b" />

Lock the resource group
python3 azlocal.py group lock rg-icdfa-lab

<img width="1424" height="423" alt="AdobeExpressPhotos_a5aa1e4e60a14fe59fe7fbe9e461303b_CopyEdited" src="https://github.com/user-attachments/assets/d0b3c907-97b0-42dc-a126-5767179d2025" />


Inspect simulated policy

python3 azlocal.py policy

<img width="1028" height="290" alt="AdobeExpressPhotos_bd495fcc1106402698d9882511b21f2f_CopyEdited" src="https://github.com/user-attachments/assets/38f17ab9-0f86-49c1-9592-fe76725bd7cb" />



Unlock the resource group 
python3 azlocal.py group unlock rg-icdfa-lab

<img width="1467" height="343" alt="AdobeExpressPhotos_58564221bc754af4bd1d2ef0bc2c7b9c_CopyEdited" src="https://github.com/user-attachments/assets/f98e5fcf-9f13-49c9-877d-9cffbde977c2" />


Display recent audit logs

python3 azlocal.py monitor logs --limit 12

<img width="2545" height="1353" alt="AdobeExpressPhotos_5100495af78b4484bbb83ce5e4bc546a_CopyEdited" src="https://github.com/user-attachments/assets/f6d49ebb-5cf4-43bf-a6fd-35331fe6e671" />


Expected result: Audit records showing relevant events, such as resource group creation, role assignment, lock and unlock operations, and their outcomes, depending on what the simulator records.


Investigation Questions
1. Which principal can create subscription resources, and why?
The subscription administrator principal can create resources because it has the required higher-level permissions.

2. Why does Reader not permit VM creation?
Reader provides read-only access and does not grant write or resource-creation permissions.

3. What is the purpose of owner/environment tags and a resource lock?
Owner and environment tags improve accountability, identification and governance. A resource lock helps prevent accidental modification or deletion.

4. How would a real Azure administrator validate effective role assignments and policy compliance?
By reviewing role assignments and inherited permissions in Azure IAM, checking Azure Policy compliance, and auditing administrative actions through Azure Activity Log.


Governance recommendations
1. Apply least-privilege access and require approved elevation for administrative tasks.
2. Enforce resource tagging, protect critical resources with locks, and regularly review audit logs.
















