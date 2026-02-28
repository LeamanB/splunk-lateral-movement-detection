# Splunk Lateral Movement Detection

Behavioral detection queries for identifying lateral movement patterns using Windows authentication telemetry.

## Detections

**RDP Multi-Host Authentication**  
Flags accounts authenticating to 3+ systems via RDP, indicating potential post-compromise pivoting.

**SMB Share Enumeration**  
Flags accounts accessing 5+ distinct network shares, indicating reconnaissance behavior.

## Event IDs Used
- 4624: Successful logon (RDP detection)
- 5140: Network share accessed (SMB enumeration)

## MITRE ATT&CK Coverage
- T1021.001: Remote Desktop Protocol
- T1135: Network Share Discovery