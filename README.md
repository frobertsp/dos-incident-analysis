# dos-incident-analysis
Google Cybersecurity: Connect and Protect: Networks and Network Security: Incident report analysis

Analysis of a simulated denial-of-service (DoS) attack using the NIST Cybersecurity Framework (CSF).

## Summary

- A multimedia company experienced a two-hour network outage caused by an ICMP flood attack. 
- An improperly configured firewall allowed incoming ICMP traffic to overwhelm the network. 
- The incident management team blocked incoming ICMP packets, shut down non-critical services and restored critical services.

## Identify

- The attack targeted network availability. 
- The main vulnerability was an improperly configured firewall. 
- Regular network audits and firewall configuration reviews should be performed to identify similar vulnerabilities.

## Protect

- Limit the rate of incoming ICMP packets.
- Implement source IP verification to reduce IP spoofing.
- Regularly review and update firewall rules.
- Use an intrusion prevention system (IPS) to filter suspicious traffic.

## Detect

- Monitor network traffic for abnormal patterns.
- Use an intrusion detection system (IDS) to identify suspicious activity.
- Configure alerts for unusually high volumes of ICMP traffic.

## Respond

- Block malicious traffic and temporarily disable non-critical services.
- Analyze firewall logs and captured network traffic.
- Notify management and affected employees.
- Document the incident and update response procedures.

## Recover

- Restore critical network services first.
- Gradually restore non-critical services.
- Verify network availability and monitor for recurring suspicious activity.
- Inform employees once normal operations have resumed.

## What I practiced

- Network incident analysis
- Applying the NIST Cybersecurity Framework
- Identifying network vulnerabilities
- Incident response and recovery planning
