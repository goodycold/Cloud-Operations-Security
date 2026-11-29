Case study: A storage configuration is accidentally made public, and a deployment action changes VM state.
The administrator must detect the insecure setting, return storage to private access, verify data integrity, and
recover a known-good inventory snapshot

MACHINE : PARROT OS THROUGH SSH 
A. Simulate insecure storage configuration
Create the storage account 

python3 azlocal.py storage create sticdfalab --group rg-icdfa-lab

<img width="2545" height="730" alt="AdobeExpressPhotos_10dac1be9f7d42a7acc2853270f0ab2c_CopyEdited" src="https://github.com/user-attachments/assets/b35a6208-c5aa-491c-86cc-f9da550c99a0" />

Enable public access and disable HTTPS-only

python3 azlocal.py storage set sticdfalab --public-access true --https-only false

 <img width="2239" height="317" alt="AdobeExpressPhotos_5c873715205d411081e1d3bc6bde0938_CopyEdited" src="https://github.com/user-attachments/assets/a5b43f20-964a-430c-b391-9594661ad9bc" />


Detect insecure storage settings

python3 azlocal.py policy
<img width="1428" height="498" alt="AdobeExpressPhotos_a251b9f17e414490b45e5bd789e1464f_CopyEdited" src="https://github.com/user-attachments/assets/1c48f500-502f-40dc-80f0-75462952e63b" />


Disable public access and enforce HTTPS-only

python3 azlocal.py storage set sticdfalab --public-access false --https-only true
<img width="2350" height="252" alt="AdobeExpressPhotos_43950e63735845fea4095c36903627aa_CopyEdited" src="https://github.com/user-attachments/assets/152d06b1-8f65-4034-b33a-5e0f62225753" />

Verify remediation
python3 azlocal.py policy

<img width="1456" height="223" alt="AdobeExpressPhotos_dc557f913cf94d02a3b0bf2f17566c64_CopyEdited" src="https://github.com/user-attachments/assets/0cbf124c-bbef-465e-92f9-761351e8f392" />

B. Object upload and SHA-256 verification
Upload operations data

python3 azlocal.py blob upload sticdfalab operations-file --file samples/operations_data.txt

<img width="2341" height="209" alt="AdobeExpressPhotos_9913682a62b64f1396116ae96bc0a7a1_CopyEdited" src="https://github.com/user-attachments/assets/5675af6e-aa2a-4aac-9c6f-cc36c855994f" />

Verify the uploaded object

python3 azlocal.py blob verify sticdfalab operations-file

<img width="2275" height="199" alt="AdobeExpressPhotos_4826806642774608aed2f2a94d12e581_CopyEdited" src="https://github.com/user-attachments/assets/4c2a1e3f-cc03-4d77-92b1-840554efe52b" />


List storage objects

python3 azlocal.py blob list sticdfalab
<img width="1867" height="261" alt="AdobeExpressPhotos_9d4aeae1f31c44fa8604a7236ac5818c_CopyEdited" src="https://github.com/user-attachments/assets/78886bba-4db6-4baa-8acd-ae454858eaf0" />


C. Inventory backup and restoration
Create the backup

python3 azlocal.py backup create known-good

<img width="1893" height="202" alt="AdobeExpressPhotos_3df8bda80fba40f89097a9811d77156d_CopyEdited" src="https://github.com/user-attachments/assets/5813af4a-ff25-4380-b04e-e486716eb695" />


Stop the simulated VM

python3 azlocal.py vm stop vm-demo

<img width="1582" height="296" alt="AdobeExpressPhotos_3f208f98860545099f299a86656864ed_CopyEdited" src="https://github.com/user-attachments/assets/b83ff793-d0f9-4369-840b-7fb5fd986e24" />


Inspect the VM inventory

python3 azlocal.py vm list

<img width="1634" height="300" alt="AdobeExpressPhotos_746005986bbc4c9d9a5cf0541cb44df0_CopyEdited" src="https://github.com/user-attachments/assets/44386607-6351-4e3f-a366-374c66b5f99e" />


Restore the backup

python3 azlocal.py backup restore known-good --confirm

<img width="2408" height="171" alt="AdobeExpressPhotos_3837f888436d45fea4456b987742e180_CopyEdited" src="https://github.com/user-attachments/assets/8f80953b-8d34-49d7-aeba-c7a160b2f3dd" />


Verify the restored inventory

python3 azlocal.py vm list

<img width="1528" height="298" alt="AdobeExpressPhotos_ae4849a4c99a4f35a54825729af47a01_CopyEdited" src="https://github.com/user-attachments/assets/0746e513-35ee-472d-8084-890049fedabe" />

Expected observation: the simulated VM returns to the inventory state recorded at backup. The backup JSON
includes a digest verified before restoration.




Investigation Answers (Brief)
1. Insecure settings: Public access was enabled and HTTPS-only was disabled. Corrected by disabling public access and enforcing HTTPS.

2. SHA-256 vs Backup: SHA-256 checks data integrity; backups preserve data or configurations for restoration.

3. Backup limitations: The lab restores only simulated VM inventory, not actual disks, operating systems, or cloud resources.

4. RTO and RPO: Test by simulating failures, restoring backups, measuring recovery time (RTO), and measuring data loss (RPO).












