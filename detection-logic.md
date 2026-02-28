# Lateral Movement Detection Logic

## RDP Multi-Host Pattern
Detects accounts authenticating via RDP (Logon Type 10) to 3+ distinct systems.
Indicates potential lateral movement after initial compromise.

**EventID:** 4624  
**Logon Type:** 10 (RDP)  
**Threshold:** 3+ unique destination hosts  
**MITRE ATT&CK:** T1021.001 (Remote Desktop Protocol)

## SMB Share Enumeration
Detects accounts accessing 5+ distinct network shares.
Indicates reconnaissance or data discovery activity.

**EventID:** 5140  
**Threshold:** 5+ unique share names  
**MITRE ATT&CK:** T1135 (Network Share Discovery)