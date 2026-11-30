# Practical 01 — Netdiscover: Devices on the Same Network

**Date:** 30 November 2026 · **Contributor:** AceOS · **Status:** Completed (authorised VirtualBox lab)

## Objective
Identify hosts on the lab subnet and record their IP addresses, link-layer vendor information and the limitations of ARP-based discovery.

## Scope and environment
- Kali Linux VM: `10.0.2.15`
- Windows 11 Enterprise Evaluation VM: `10.0.2.3`
- Shared named VirtualBox **NAT Network**, DHCP enabled, prefix `10.0.2.0/24`
- The laptop connects via Wi-Fi, but both guests use VirtualBox virtual Ethernet adapters. An external Wi-Fi adapter is unnecessary for this exercise.
- Only the researcher's lab systems and their virtual network are in scope; the instructor's real-network demonstration was **not** reproduced.

## Command executed
```bash
netdiscover -r 10.0.2.1/24
```
`-r` specifies the IPv4 discovery range. The `/24` network prefix corresponds to 256 total addresses (typically 254 assignable host addresses), not 256 live devices. Netdiscover observes ARP requests/replies and can identify local link-layer neighbors.

## Observations
The screenshot shows **“Currently scanning: Finished!”** and **6 captured ARP request/reply packets from 2 hosts** (total size 360 bytes).

| IPv4 address | Observed vendor label | Interpretation |
|---|---|---|
| `10.0.2.2` | PCS Systemtechnik GmbH | VirtualBox-related network component; exact role not independently verified |
| `10.0.2.3` | PCS Systemtechnik GmbH | Independently known Windows 11 VM |

The screenshot contains MAC addresses, omitted from this public report. Kali was not listed in Netdiscover's reported hosts. A vendor label reflects the registered interface identifier, not conclusive proof of the computer's model or operating system.

## What this demonstrates
ARP discovery is useful for local asset inventory, but results are not guaranteed to enumerate all devices. Compare with [Practical 02 — Nmap/Zenmap](../Practical-02-Nmap-Zenmap/README.md), which found four hosts on the same subnet.

## Evidence handling
Original screenshot: `netdiscover.jpg` in the local documentation archive, **not yet attached to GitHub**. Do not upload screenshots containing unredacted identifiers or account information.

**Authorised training only.** No exploitation, unauthorised access or packet interception was attempted in this practical.
