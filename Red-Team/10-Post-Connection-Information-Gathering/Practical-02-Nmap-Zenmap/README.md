# Practical 02 — Nmap / Zenmap: Host, Port, Service and OS Discovery

**Date:** 30 November 2026 · **Contributor:** AceOS · **Status:** Completed

## Objective
Compare the three Zenmap profiles demonstrated during the course and distinguish actual scan results from operating-system and vendor guesses. Zenmap is a GUI for the same Nmap scanning engine; its **Command** field shows the Nmap command that executes.

## Authorised scope
- VirtualBox NAT Network `10.0.2.0/24`; target was entered as `10.0.2.1/24`
- Kali Linux VM `10.0.2.15`
- Windows 11 Enterprise Evaluation VM `10.0.2.3`
- Remaining observed infrastructure `10.0.2.1`, `10.0.2.2`
- No scanning of strangers' devices or external websites.

## Profile commands and explanation
| Zenmap profile | Command observed in the GUI | Meaning |
|---|---|---|
| Ping Scan | `nmap -sn 10.0.2.1/24` | Find hosts without port scanning; `-sn` does not necessarily mean only ICMP is used |
| Quick Scan | `nmap -T4 -F 10.0.2.1/24` | Faster scan of 100 common ports; `-F` is fast mode |
| Quick Scan Plus | `nmap -sV -T4 -O -F --version-light 10.0.2.1/24` | Common-port scan plus service/version probing and OS fingerprinting; `--version-light` limits probe intensity |

The earlier spoken mention of `-n` was corrected: the executed Ping Scan was **`-sn`**, not `-n -sn`.

## Verified baseline results, before IIS was enabled
| Profile | Time | Outcome |
|---|---:|---|
| Ping Scan | 3.27 s | 256 IPv4 addresses considered; **4 hosts up** |
| Quick Scan | 17.20 s | Four hosts up; 100 TCP ports tested per host |
| Quick Scan Plus | 21.61 s | Four hosts up; no confidently identified OS for Windows at baseline |

### Host results from baseline Quick Scan
| Address | 100 tested TCP ports | Known or reported device |
|---|---|---|
| `10.0.2.1` | **100 closed** (reset) | Virtual networking, QEMU virtual NIC label |
| `10.0.2.2` | **100 closed** (reset) | Virtual networking, Oracle VirtualBox NIC label |
| `10.0.2.3` | **100 filtered** (no response) | Windows 11 VM, independently known from lab setup |
| `10.0.2.15` | **100 filtered** (no response) | Kali VM, independently known from lab setup |

A **closed** TCP port responded that there is no listening service; **filtered** means Nmap could not determine its state from the probes (commonly due to a filter/firewall). These are **not interchangeable**. A result covering 100 common ports says nothing conclusive about untested ports.

### OS detection caveat
The baseline Quick Scan Plus produced unreliable guesses, including unrelated devices such as doorbells, cameras and garage-door controllers for virtual interfaces. Nmap warned that OS detection may be unreliable without suitable open/closed port evidence. A 92% or 97% match is **fingerprint similarity**, not a calibrated statistical probability that the guess is correct. The Windows target's true OS is known from its installation, not determined from the baseline scan.

## Interpretation
- Compared with Netdiscover's two displayed ARP neighbors, Nmap listed **four hosts**, including local Kali.
- The instructor's devices, iPhone SSH service and vulnerable-service demonstrations are **lecture examples**, not results of this lab.
- Identifying a service and version supports authorised vulnerability *assessment*; it does not establish that a vulnerability exists or that exploitation succeeded.
- The following [independent IIS experiment](../Practical-03-IIS-HTTP-Service-Assessment/README.md) deliberately changed the Windows VM to give Nmap one known HTTP service to find.

## Original evidence
Photographs collected and reviewed during the lesson: `baseline-ping.jpg`, `baseline-quick.jpg`, `baseline-plus-gateway.jpg`, and `baseline-plus-windows.jpg`. They remain in the local ZIP archive, **not yet published to GitHub**.

**Authorised, contained lab only.** No exploit was attempted.
