# Network Hacking — Post-Connection Attacks: Man-in-the-Middle (MITM)

**Contributor:** AceOS | **Track:** Red Team | **Started:** 21 December 2026 | **Status:** In progress — theory only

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

### Security implications
- Confidentiality: an intermediary may observe exposed information.
- Integrity: an intermediary may attempt to alter traffic.
- Availability: failed forwarding or interference can interrupt communication.
- TLS with proper certificate validation helps protect application data against reading and undetected modification. It does not prevent every form of traffic observation or disruption.

### Defensive relevance
Monitor unexpected changes to gateway MAC mappings and duplicate-address anomalies. Where supported and appropriately configured, Dynamic ARP Inspection and segmentation help reduce local ARP spoofing risk. Use encrypted protocols and heed certificate warnings.

## Progress
- [x] Explained the general MITM concept in my own words.
- [x] Distinguished observation from alteration and ARP poisoning from router monitoring.
- [x] Reviewed ARP poisoning at a conceptual level.
- [ ] Complete remaining lectures.
- [ ] Perform authorised practicals in the isolated lab.
- [ ] Review and publish redacted practical evidence when available.

**Evidence:** Discussion-based learning notes; no MITM or ARP poisoning practical, interception result, tool execution or screenshots are claimed as completed. Kali host account recovery completed before the lesson and is documented separately in [Kali troubleshooting](../01-Kali-and-Network-Fundamentals/Kali-Account-Recovery.md).

**Authorised, isolated training environments only.** See [publication safety](../../docs/PUBLICATION-SAFETY.md).
