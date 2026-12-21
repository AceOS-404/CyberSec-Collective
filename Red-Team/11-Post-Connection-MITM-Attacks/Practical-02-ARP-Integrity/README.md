# Practical 02 — ARP cache integrity observations

**Scope:** Contributor-owned Kali and Windows VirtualBox guests.

## Observations
Before the exercise, Windows displayed its normal gateway mapping. The subsequent photograph shows repeated ARP replies in Kali and a changed dynamic gateway MAC mapping in Windows. This supports a finding of ARP cache poisoning in the lab. Application traffic interception, credential exposure and successful forwarding were not independently verified.

## Defensive significance
Unexpected changes to gateway mappings warrant investigation. Compare against trusted network inventory, monitor ARP anomalies, and consider Dynamic ARP Inspection where supported. Properly validated TLS protects application contents even when local routing is compromised.

## Evidence
Before and after photographs reviewed in the training conversation. Image publication pending; device identifiers omitted. No packet capture supplied. Lesson 02 completion confirmed by contributor on 21 December 2026. The photographs show the baseline and changed Windows gateway mapping; they do not establish successful application traffic interception.

**Authorised isolated lab only.**
