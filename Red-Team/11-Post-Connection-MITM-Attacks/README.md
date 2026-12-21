# Network Hacking — Post-Connection Attacks: Man-in-the-Middle (MITM)

**Contributor:** AceOS | **Track:** Red Team | **Started:** 21 December 2026 | **Status:** In progress — 2 of 16 lessons completed (12.5%)

## Lesson 01 — What is ARP poisoning and a MITM attack?

### My understanding
A man-in-the-middle (MITM) attack places an intermediary in the communication path between two endpoints. The intermediary may relay traffic so communication appears normal, observe accessible information, or try to modify information in transit.

A compromised or monitored router can also expose traffic, but monitoring a router is not necessarily an active MITM attack. Router access alone does not bypass properly validated end-to-end encryption. There are multiple mechanisms for establishing an intermediary; ARP poisoning is one example on a local IPv4 network.

### Normal versus intercepted traffic

```text
Normal:
Client <--> Router / gateway <--> Internet resource

Conceptual MITM traffic path:
Client <--> Intermediary <--> Router / gateway <--> Internet resource
```

### ARP fundamentals
Address Resolution Protocol (ARP) resolves IPv4 addresses to local link-layer (MAC) addresses. ARP poisoning involves false ARP information causing a device to associate an IPv4 address with an incorrect MAC address. For example, a corrupted gateway mapping can redirect local traffic toward another device. Redirection alone does not guarantee successful forwarding, access to encrypted content or modification of authenticated traffic; it may also disrupt connectivity.

### ARP request and reply — lesson example

The learner distinguished logical addressing from delivery on a local link:

- IPv4 identifies the logical destination and supports routing across networks.
- MAC addresses identify interfaces for frame delivery on the current Ethernet or Wi-Fi link.
- For a destination outside the local subnet, a host normally resolves the next-hop gateway's IPv4 address, not the remote server's MAC address.

Illustrative course topology (not measured lab results):

| Device | Example IPv4 address |
|---|---|
| Gateway | 10.0.2.1 |
| Device B | 10.0.2.5 |
| Device C | 10.0.2.6 |
| Device D | 10.0.2.7 |

1. The requesting host already knows the target IPv4 address (10.0.2.6).
2. If the corresponding mapping is not cached, it normally broadcasts an ARP request asking which interface owns that IPv4 address.
3. Device C normally replies with its MAC address, allowing the requester to address local frames correctly.

Wireshark can display IPv4 addresses and ARP exchanges visible to its capture interface. A passive capture does not necessarily enumerate every device. Network discovery and the resolution of one known IPv4 address are distinct tasks.

### Why ARP poisoning is possible
ARP does not authenticate advertised IPv4-to-MAC mappings. Some implementations may accept unsolicited replies; acceptance depends on host behavior and network protections. Corrupted neighbor mappings can place an intermediary in the traffic path in both directions. This is a conceptual explanation, not an observed attack result. Ordinary ARP requests and replies are not themselves evidence of malicious activity.

### Security implications
- Confidentiality: an intermediary may observe exposed information.
- Integrity: an intermediary may attempt to alter traffic.
- Availability: failed forwarding or interference can interrupt communication.
- TLS with proper certificate validation helps protect application data against reading and undetected modification. It does not prevent every form of traffic observation or disruption.

### Defensive relevance
Monitor unexpected changes to gateway MAC mappings and duplicate-address anomalies. Where supported and appropriately configured, Dynamic ARP Inspection and segmentation help reduce local ARP spoofing risk. Use encrypted protocols and heed certificate warnings.

## Practical work

- [Practical 01 — ARP cache inspection and neighbor resolution](Practical-01-ARP-Cache/README.md): Windows guest was initially missing from Kali's ARP cache; after a successful connectivity check, the entry appeared.

## Lesson 02 — Intercepting network traffic
**Status:** Completed — 21 December 2026.

The lesson introduced ARP spoofing as a traffic redirection technique and Wireshark as a separate packet capture and analysis tool. The learner compared the Windows ARP cache before and after a controlled exercise in their VirtualBox lab. The changed gateway mapping supports ARP poisoning; successful application traffic interception and credential exposure were not verified. Encryption remains a separate protection.

- [Practical 02 — ARP cache integrity observations](Practical-02-ARP-Integrity/README.md)

## Progress
- [x] Lesson 01 — What is ARP poisoning and a MITM attack?
- [x] Explained the general MITM concept in my own words.
- [x] Distinguished observation from alteration and ARP poisoning from router monitoring.
- [x] Reviewed ARP poisoning at a conceptual level.
- [x] Explained normal ARP request/reply flow and Wireshark's visibility limits.
- [x] Completed Practical 01 — normal ARP cache inspection and connectivity.
- [x] Lesson 02 — Intercepting network traffic.
- [ ] Complete remaining 14 lectures.
- [ ] Document authorised practicals if the remaining course includes them.
- [ ] Review and publish redacted practical evidence when available.

**Evidence:** Discussion-based theory and photograph-reviewed ARP cache/connectivity practical. The photograph has not been published. ARP cache poisoning was observed in Practical 02; successful traffic interception was not verified. Kali host account recovery completed before the lesson and is documented separately in [Kali troubleshooting](../01-Kali-and-Network-Fundamentals/Kali-Account-Recovery.md).

**Authorised, isolated training environments only.** See [publication safety](../../docs/PUBLICATION-SAFETY.md).
