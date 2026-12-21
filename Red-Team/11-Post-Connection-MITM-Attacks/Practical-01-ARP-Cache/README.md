# Practical 01 — ARP cache inspection and neighbor resolution

**Date:** 21 December 2026 | **Contributor:** AceOS | **Status:** Completed (reported live in the training conversation)

## Objective and authorised scope
Observe ordinary ARP neighbor resolution and troubleshoot a missing cache entry using the contributor's own Kali Linux and Windows virtual machines. Both were previously configured on a shared VirtualBox NAT Network; configuration was not independently rechecked during this exercise. No external targets, spoofed ARP replies, packet interception or MITM attack were involved.

## Procedure and results

| Step | Command | Observed outcome |
|---|---|---|
| Inspect Linux ARP cache | `arp -a` | Existing entry or entries appeared on eth0; Windows peer was absent. |
| Confirm Windows address | `ipconfig` | Windows reported its lab IPv4 address. |
| Test connectivity from Kali | `ping -c 4 <Windows-lab-IP>` | Contributor confirmed replies were received. |
| Inspect cache again | `arp -a` | Contributor confirmed the Windows peer appeared with its address mapping. |

The placeholder represents the Windows guest's IPv4 address, obtained from its own network configuration. Actual device MAC addresses are omitted from this public report.

## What I learned
- `arp -a` displays the current cached IPv4 neighbor mappings, not a complete network inventory.
- A local peer may be absent until the machine tries to communicate with it; entries also age out.
- A hostname of `?` indicates the display could not resolve a hostname; it does not necessarily mean the mapping is invalid.
- A normal terminal is sufficient for these read-only checks and ordinary ping on this Kali installation; a persistent root shell is unnecessary.
- ICMP echo replies and the subsequent neighbor entry are consistent with successful communication and ARP resolution. They are not evidence of a poisoning attack.
- A learner's output may differ from a lecturer's based on the network's topology, prior communications and cache state.

## Evidence and limitations
Results are contributor-reported. No packet capture or screenshots were supplied for this exercise; no exact latency, loss percentage or MAC value is claimed. An ARP cache entry alone is not proof of a device's identity or that its mapping is trustworthy.

**Authorised lab only.** [Back to Section 11](../README.md).
