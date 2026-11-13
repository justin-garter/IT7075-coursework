# Sources

All 12 alerts in `my_alerts.json` were written for this project. Asset names (CUI-FS01, DC01, ENG-WS-xx, OT-LINE3, LAB-VM-03) belong to a fictional company. No text was copied from a real security console. Each alert is modeled on a common alert type:

| Alerts | Alert type it is modeled on |
|---|---|
| A01 | EDR ransomware detection; MITRE ATT&CK T1486, Data Encrypted for Impact |
| A02 | Windows Security Event 4728, a member was added to a security-enabled global group; MITRE ATT&CK T1098, Account Manipulation |
| A03 | Data loss prevention / proxy alert; MITRE ATT&CK T1567.002, Exfiltration to Cloud Storage |
| A04 | EDR credential access detection; MITRE ATT&CK T1003.001, OS Credential Dumping: LSASS Memory |
| A05 | Microsoft Entra ID impossible travel sign-in alert; MITRE ATT&CK T1078, Valid Accounts |
| A06 | ICS network IDS alert; MITRE ATT&CK for ICS T0855, Unauthorized Command Message |
| A07 | Vulnerability scanner report |
| A08 | Change-managed patch deployment |
| A09 | Windows Security Event 4740, a user account was locked out |
| A10 | EICAR anti-malware test file (eicar.org) |
| A11 | Backup job warning |
| A12 | Perimeter firewall deny log |

MITRE ATT&CK: https://attack.mitre.org
