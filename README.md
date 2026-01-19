
# SOC Incident Investigation & Threat Analysis Lab

## Overview
This project simulates the role of a Security Operations Center (SOC) analyst by analyzing security alerts, investigating incidents, and documenting response actions based on real-world cybersecurity scenarios.

## Objectives
- Understand SOC workflows and alert handling
- Analyze security events and identify threats
- Map incidents to MITRE ATT&CK techniques
- Practice incident documentation and reporting

## Scenarios Covered
- Brute-force login attempts
- Phishing email detection
- Malware infection indicators

## Methodology
1. Review alert or log data
2. Identify suspicious behavior
3. Classify the incident severity
4. Map to MITRE ATT&CK techniques
5. Recommend response actions

## Skills Demonstrated
- Security event analysis
- Incident response fundamentals
- Threat identification
- Documentation & reporting
- SOC analyst mindset

## Status
Actively expanding with new scenarios and analysis.
# Incident 001 – Brute Force Login Attempt

## Alert Summary
Multiple failed SSH login attempts detected from a single external IP address within a short time frame.

## Data Reviewed
- Authentication logs
- Source IP address
- Failed login count

## Analysis
The activity indicates a possible brute-force attack targeting user credentials.

## MITRE ATT&CK Mapping
- Technique: T1110 – Brute Force

## Severity
Medium

## Recommended Response
- Block the source IP
- Enforce strong password policies
- Enable account lockout mechanisms
- Monitor for further suspicious activity

## Conclusion
Early detection of brute-force attempts helps prevent unauthorized access and potential system compromise. 
# Incident 002 – Phishing Email Detection

## Alert Summary
A suspicious email was reported by a user containing an external link and urgent messaging.

## Indicators Identified
- Suspicious sender address
- Urgency language
- Unknown external link

## Analysis
The email exhibits classic phishing characteristics aimed at credential harvesting.

## MITRE ATT&CK Mapping
- Technique: T1566 – Phishing

## Severity
Medium

## Recommended Response
- Block sender domain
- Educate users on phishing awareness
- Scan affected inboxes
- Monitor for similar emails

## Conclusion
User awareness combined with quick SOC response reduces phishing risks.
# Incident 003 – Possible Malware Activity

## Alert Summary
Unusual outbound network traffic detected from an internal endpoint.

## Analysis
Traffic patterns suggest potential malware communication with an external command-and-control server.

## MITRE ATT&CK Mapping
- Technique: T1071 – Application Layer Protocol

## Severity
High

## Recommended Response
- Isolate the affected system
- Perform malware scan
- Investigate persistence mechanisms
- Reset affected credentials

## Conclusion
Rapid containment is critical to prevent lateral movement and data exfiltration.
# SOC Workflow Notes

## SOC Responsibilities
- Monitor security alerts
- Investigate incidents
- Respond and escalate threats
- Document findings

## Incident Response Lifecycle
1. Detection
2. Analysis
3. Containment
4. Eradication
5. Recovery
6. Lessons Learned
