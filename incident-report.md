# Incident report: ICMP flood attack

## Scenario

A multimedia company experienced a two-hour network outage after a malicious actor flooded its network with ICMP packets through an improperly configured firewall.

Employees could no longer access internal network resources. The incident management team blocked incoming ICMP traffic, disabled non-critical services and restored critical services.

## Identify

The incident was a denial-of-service (DoS) attack affecting network availability. The primary vulnerability was an improperly configured firewall.

## Protect

- Implement ICMP rate limiting.
- Enable source IP verification to mitigate IP spoofing.
- Configure an IPS to filter suspicious traffic.
- Perform regular firewall configuration audits.

## Detect

- Monitor network traffic and bandwidth usage.
- Configure alerts for abnormal ICMP traffic volumes.
- Use an IDS to detect suspicious network activity.

## Respond

- Contain the attack by filtering malicious traffic.
- Temporarily disable non-critical services.
- Collect and analyze firewall logs and packet captures.
- Notify affected employees and management.
- Document findings and update incident response procedures.

## Recover

- Restore critical services first.
- Verify network stability before restoring remaining services.
- Monitor traffic for recurring attacks.
- Review the incident to improve future recovery procedures.
