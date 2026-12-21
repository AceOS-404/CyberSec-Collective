# Practical 02 — ARP cache integrity observations

**Scope:** Contributor-owned Kali and Windows VirtualBox guests.

## Observations
Before the exercise, Windows displayed its normal gateway mapping. The subsequent photograph shows repeated ARP replies in Kali and a changed dynamic gateway MAC mapping in Windows. This supports a finding of ARP cache poisoning in the lab. Application traffic interception, credential exposure and successful forwarding were not independently verified.

## Defensive significance
Unexpected changes to gateway mappings warrant investigation. Compare against trusted network inventory, monitor ARP anomalies, and consider Dynamic ARP Inspection where supported. Properly validated TLS protects application contents even when local routing is compromised.

## Evidence
Before and after photographs reviewed in the training conversation. Image publication pending; device identifiers omitted. No packet capture supplied. Lesson completion not yet confirmed.

**Authorised isolated lab only.**
