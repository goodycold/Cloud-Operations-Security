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














