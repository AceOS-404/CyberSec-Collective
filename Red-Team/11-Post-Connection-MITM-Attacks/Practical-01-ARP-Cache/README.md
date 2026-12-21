# Practical 01 — ARP cache inspection and neighbor resolution

**Date:** 21 December 2026 | **Contributor:** AceOS | **Status:** Completed (photographic evidence reviewed)

## Objective and authorised scope
Observe ordinary ARP neighbor resolution and troubleshoot a missing cache entry using the contributor's own Kali Linux and Windows virtual machines. Both were previously configured on a shared VirtualBox NAT Network; configuration was not independently rechecked during this exercise. No external targets, spoofed ARP replies, packet interception or MITM attack were involved.

## Procedure and results

| Step | Command | Observed outcome |
|---|---|---|
| Inspect Linux ARP cache | `arp -a` | Existing entry or entries appeared on eth0; Windows peer was absent. |
| Confirm Windows address | `ipconfig` | Windows reported 10.0.2.3, subnet mask 255.255.255.0 and gateway 10.0.2.1. |
| Test connectivity from Kali | `ping -c 4 <Windows-lab-IP>` | 4 transmitted, 4 received, 0% packet loss; average RTT 0.769 ms. |
| Inspect cache again | `arp -a` | 10.0.2.3 appeared on eth0 with a MAC mapping. |

The placeholder represents the Windows guest's IPv4 address, obtained from its own network configuration. Actual device MAC addresses are omitted from this public report.

## What I learned
- `arp -a` displays the current cached IPv4 neighbor mappings, not a complete network inventory.
- A local peer may be absent until the machine tries to communicate with it; entries also age out.
- A hostname of `?` indicates the display could not resolve a hostname; it does not necessarily mean the mapping is invalid.
- A normal terminal is sufficient for these read-only checks and ordinary ping on this Kali installation; a persistent root shell is unnecessary.
- ICMP echo replies and the subsequent neighbor entry are consistent with successful communication and ARP resolution. They are not evidence of a poisoning attack.
- A learner's output may differ from a lecturer's based on the network's topology, prior communications and cache state.

## Evidence and limitations
The supplied photograph was reviewed and confirms the results above. It shows both VirtualBox guests and a root terminal in Kali (root was not required). Device identifiers are omitted from this report. The image is not yet published. No packet capture was supplied. An ARP cache entry alone is not proof of a device's identity or that its mapping is trustworthy.

**Authorised lab only.** [Back to Section 11](../README.md).
