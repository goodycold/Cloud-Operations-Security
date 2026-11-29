Case study: Operational telemetry indicates sustained high resource utilisation while the audit trail includes
changes to access permissions, storage settings and network rules. The operations team must prioritise
findings and produce evidence suitable for management review

MACHINE : PARROT THROUGH SSH 

A. Simulated metrics and alerting

Create CPU monitoring rule

python3 azlocal.py monitor rule high-cpu --threshold 85

<img width="2364" height="575" alt="AdobeExpressPhotos_7d0e19e8877e4057b73b4621ee99ffbe_CopyEdited" src="https://github.com/user-attachments/assets/490b091e-fb3a-4309-9df3-c2fbcb429c07" />

 
Generate monitoring samples

python3 azlocal.py monitor sample

<img width="2542" height="732" alt="AdobeExpressPhotos_ffbb083d57cb4c8295b91310c2040a3d_CopyEdited" src="https://github.com/user-attachments/assets/1025e489-8e07-4219-9cf8-7cbb5a140bfc" />

Check alerts

python3 azlocal.py monitor alerts


B. Audit and compliance review
Review audit logs

python3 azlocal.py monitor logs --limit 25

<img width="2545" height="1257" alt="AdobeExpressPhotos_331983c0b87b4bde920a0632ae9bd5cf_CopyEdited" src="https://github.com/user-attachments/assets/3f06ce63-4782-420a-bae9-e70f5760615c" />


<img width="2544" height="1258" alt="AdobeExpressPhotos_6f0e92f82ca3442e8ca5f8df8740ebd9_CopyEdited" src="https://github.com/user-attachments/assets/e553c9e6-4128-4359-a366-c3ca9795a206" />


Review security policies

python3 azlocal.py policy

<img width="1754" height="230" alt="AdobeExpressPhotos_6377013a38444f17b219a82e05d04cd4_CopyEdited" src="https://github.com/user-attachments/assets/3e502d10-eb53-417a-9325-b6727f533218" />

Review resource groups

python3 azlocal.py group list


<img width="2545" height="330" alt="AdobeExpressPhotos_280f51e9111941dda5050c62908d21b0_CopyEdited" src="https://github.com/user-attachments/assets/1dc28a33-a71c-42ed-a267-221b76853e95" />

python3 azlocal.py nsg list

<img width="1333" height="425" alt="AdobeExpressPhotos_5d4d0a089afe4eada4a9a74053cecba0_CopyEdited" src="https://github.com/user-attachments/assets/dee41f75-b20e-4f7c-aae5-7ea1b3218445" />



Event sequencing: Shows the order of changes made during the labs, including access permissions, storage settings and network rules.



Who changed what and why: Identifies the fictional administrator or analyst who made each change and the purpose, such as restricting access, securing storage or removing an exposed SSH rule.



Log retention: Preserves evidence of these changes for security investigations, accountability and compliance.


C. Final assurance report

Create a folder to store the final report.

mkdir -p evidence
python3 azlocal.py report --output evidence/cloud_operations_report.json

<img width="2079" height="216" alt="AdobeExpressPhotos_4349af0893b249d8ba33d770b892a0b2_CopyEdited" src="https://github.com/user-attachments/assets/478b2324-a49f-4292-83b1-6d7e0bd5f9c3" />

Calculate SHA-256 hash

sha256sum evidence/cloud_operations_report.json

<img width="2318" height="99" alt="AdobeExpressPhotos_51a84e98a62b450f9830287ed7ab6923_CopyEdited" src="https://github.com/user-attachments/assets/61de9d78-3b04-4ba9-a77b-cc7484bcf10d" />

Risk Register

## Risk Register

| Risk ID | Asset/Process | Observed Weakness | Likelihood (1–5) | Impact (1–5) | Risk Score | Proposed Control | Owner | Evidence Reference | Residual Risk |
|---|---|---|---:|---:|---:|---|---|---|---|
| R-001 | Identity and Access Management | Excessive permissions could allow unauthorised resource actions. | 2 | 4 | 8 | Apply least privilege, approve role assignments and conduct regular access reviews. | IAM Administrator | Lab 01: Reader access test and VM creation denial. | Medium-low |
| R-002 | Network Security / SSH Access | A broad SSH rule using `0.0.0.0/0` exposes SSH to all source addresses. | 3 | 4 | 12 | Restrict SSH to approved management IP ranges and review NSG rules regularly. | Network Administrator | Lab 02: NSG priority 200 rule and its removal. | Medium |
| R-003 | Cloud Storage Configuration | Public access enabled and HTTPS-only disabled could expose stored data. | 3 | 5 | 15 | Disable public access, enforce HTTPS-only and conduct regular policy checks. | Cloud Storage Administrator | Lab 03: Storage configuration and policy checks. | Medium-low |
| R-004 | Data Integrity and Recovery | Data may be corrupted or altered. The simulated backup does not restore actual disks or object data. | 2 | 5 | 10 | Use SHA-256 verification, secure backups and regularly test recovery procedures. | Backup and Storage Administrator | Lab 03: Blob verification and backup restoration. | Medium |
| R-005 | VM Monitoring and Incident Response | High CPU utilisation may indicate service degradation or suspicious activity. | 3 | 3 | 9 | Configure alerts, investigate anomalies and correlate monitoring data with audit logs. | Security Operations Team | Lab 04: CPU monitoring rule, generated samples and alert evaluation. | Medium |

**Risk Score = Likelihood × Impact.** Scores are suggested assessments for this exercise.

## Change-Control Recommendation

All infrastructure and security changes should require documented change requests, risk assessments, management approval, testing, rollback plans and audit logging.

## Post-Incident Recommendation

Investigate audit logs, identify the root cause, contain the incident, restore affected systems using verified backups, document lessons learned and implement preventive controls.











