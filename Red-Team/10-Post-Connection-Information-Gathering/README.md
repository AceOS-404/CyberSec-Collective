# Network Hacking — Post-Connection Attacks: Information Gathering

**Contributor:** AceOS | **Track:** Red Team | **Status:** Section 10 completed; see completed practical reports below

## Objective
Prepare a disposable Windows virtual machine as an expressly authorised target for future Nmap/Zenmap network discovery from Kali Linux. No device scanning or attack is claimed here.

## Why a VM instead of a physical Windows computer?
- **Recovery:** A clean snapshot can be restored when an experiment breaks a guest configuration; real computers may need lengthy repair or restoration.
- **Isolation:** A dedicated lab interface can keep experiments off household Wi-Fi and production systems.
- **Repeatability:** The same baseline and software can be reused to compare results.
- **Evidence:** VM versions, virtual network settings, tested services and outcomes can be documented without disclosing real household device identifiers.
- **Limits:** A VM is not identical to physical hardware: drivers, networking, hypervisor artefacts and security controls can affect observations. Never claim that a result automatically applies to a real computer.

## Original planned layout: Kali Linux running on the physical host

```text
Kali Linux host (AceOS)
   | virtual host-only interface (e.g. vboxnet0)
   +--- Host-only lab network --- Windows VM (test target)
                                   |
                                   +-- Optional separate NAT adapter for updates only
```

**Networking correction:** The host is not automatically a member of a VirtualBox NAT Network. Host-only networking explicitly connects the physical Kali host and the guest to a private virtual network. Standard per-VM NAT alone is not suitable for unrestricted inbound host-to-guest discovery. If Kali and Windows are *both* VirtualBox guests, place both on the same isolated Internal Network or host-only network. Do not bridge the test target onto the household Wi-Fi.

## Setup checklist (commands are reference only — not executed in this record)

On the Kali host, verify VirtualBox:

```bash
VBoxManage --version
```

If not installed, Kali's official repository approach:

```bash
sudo apt update
sudo apt install virtualbox linux-headers-generic
```

Launch with `virtualbox`. Download an authentic Windows 11 ISO through Microsoft's official download page; an ISO is **not** installed through `apt`. In VirtualBox, create the Windows VM, attach the ISO, allocate at least 4 GB RAM and 64 GB disk (more if available), and configure the Windows 11 guest compatibility features supported by the installed VirtualBox version. Use a **Host-Only Adapter** for the lab network; add NAT only if updates are necessary, and disable NAT during experiments where full isolation matters.

After Windows setup, take a snapshot called `Windows-Clean-Baseline`. Before any scan, confirm the Kali host and the Windows guest have addresses on the intended host-only subnet and that the target is expressly in scope. Windows firewall and network profile may affect ping and scan output; record them rather than weakening protections without reason.

## Progress log — 2026-11-23

**Evidence reviewed:** A screenshot from the Kali Linux desktop shows:
- `VBoxManage --version` was run in the host terminal and returned a VirtualBox **7.2.20 Debian build** version string (the remaining build suffix is partially obscured by the browser).
- `sudo apt update` was run; terminal output shows repository package-list activity. This does **not** establish that any installation or upgrade was completed.
- Firefox is open on Microsoft's official **Windows 11 Enterprise Evaluation Center** download page with **ISO — Enterprise download, 64-bit edition** selected (not LTSC).
- Firefox's downloads panel shows that the ISO download is **in progress** (approximately 707 MB of 7.7 GB at screenshot time). The image does not prove that the download finished or that its checksum was validated.
- Windows 11 has **not** been installed in VirtualBox, and the lab networking, snapshot and scans remain pending.

**Evidence handling:** The original screenshot was reviewed in the course conversation but was **not committed** to GitHub. Any later public screenshot must be reviewed and redacted first. The screenshot is evidence only of the steps visibly completed, not a successful VM installation.

## Progress log — 2026-11-30

### Practical 01 — Discovering Devices Connected to the Same Network

Windows 11 Enterprise Evaluation is running in VirtualBox (guest name: win11). The contributor reports that the Kali and Windows guests share a NAT Network. This is distinct from the original host-only plan; physical Kali host connectivity is not established by that configuration alone. Verify the intended lab boundary before testing, as NAT Networks can permit outbound access.

Device discovery is a reconnaissance activity used to identify active systems within an authorised network. Defensively, it supports asset inventory and identification of unexpected devices. Discovery results may be incomplete because of filtering or inactive devices.

Snapshots are optional recovery precautions. Setup screenshots are retained as private reference only; public evidence will be limited to redacted screenshots demonstrating actual practical execution. Commands and results remain pending.

## Practical status
- [x] VirtualBox version checked (7.2.20 Debian build, suffix not fully visible)
- [x] Official Windows 11 Enterprise Evaluation ISO download started
- [ ] Official Windows ISO download completed and integrity verified
- [x] Windows VM created and installed
- [ ] Host-only lab network configured
- [ ] Optional Windows baseline snapshot created
- [x] Lab connectivity verified (bidirectional ICMP)
- [ ] Authorised information-gathering scan completed and documented

## Evidence policy
Only publish original screenshots after removing names, credentials, device identifiers, product keys, account details and any other private information. Record exact commands and actual outcomes; do not present planned commands as completed actions.

## References
- Kali Linux: https://www.kali.org/docs/virtualization/install-virtualbox-host/
- Oracle VirtualBox networking: https://docs.oracle.com/en/virtualization/virtualbox/7.2/user/networkingdetails.html
- Microsoft Windows 11 ISO: https://www.microsoft.com/software-download/windows11

**Authorised, controlled labs only.** This repository documents training; it is not permission to access other systems.

## Theory — Pre-connection versus post-connection

Pre-connection wireless exercises may require monitor mode and packet injection; the contributor's earlier adapter testing found packet injection unsuccessful. Post-connection exercises assume existing authorised network access and can apply to wired Ethernet or Wi-Fi. Basic IP-based device discovery between virtual guests does not inherently require a specialist wireless adapter.

Reconnaissance supports asset inventory. Packet sniffing refers to observing traffic; interception and manipulation in transit are confidentiality and integrity risks. Credentials, session tokens and one-time passwords may be exposed by insecure communications, but network membership alone does not grant access to them. TLS with certificate validation and network segmentation help mitigate these risks.

The current exercise is limited to the contributor's virtual lab. Shared NAT Network configuration and bidirectional connectivity are documented in the verification record below. No interception, manipulation or discovery result is claimed yet.


## Course resource — tools and technologies

Source: Post Connection Attacks course PDF, pages 1, 10–14, 22–25 and 31–36. This is a reference inventory, not a record of completed practicals.

| Tool or technology | Study topic | Status |
|---|---|---|
| Nmap / Zenmap | Network mapping and asset discovery | Planned |
| arpspoof | ARP spoofing concepts | Course reference |
| Bettercap | Network security assessment and MITM concepts | Course reference |
| SSLstrip | Historical HTTPS downgrade risks | Course reference |
| Mana-Toolkit | Rogue access point risks | Course reference; hardware requirements may differ |
| XArp | ARP anomaly detection | Course reference |
| Wireshark | Packet analysis and defensive monitoring | Course reference |
| HTTPS Everywhere | Historical browser encryption extension | Course reference |
| VPN | Encrypted network tunnelling; no specific product named | Course reference |

Some course references are historical; current availability and compatibility have not been verified. HTTPS Everywhere has been retired; modern browser HTTPS-only features are relevant alternatives. VPNs do not prevent every MITM scenario. Tool usage and outcomes will be recorded only after authorised lab work is evidenced.


## Windows version and course compatibility

The laboratory uses Windows 11 Enterprise Evaluation, which normally provides a 90-day evaluation period. The actual activation and remaining evaluation time have not been verified. The contributor reports that the instructor demonstrates the exercises on Windows 10 in older course recordings. Differences in Windows versions, firewall defaults, network profiles and security features may require adjustments to the laboratory procedure. Any additional steps, their rationale and observed outcomes will be documented as encountered; no compatibility workaround is claimed yet.


## Practical 01 — Network configuration troubleshooting (30 November 2026)

The contributor observed that Kali eth0 and Windows 11 both reported IPv4 address 10.0.2.15. Inspection of VirtualBox Adapter 1 settings confirmed both were configured for ordinary NAT, not NAT Network. This corrects the earlier reported shared-network configuration. Ordinary NAT provides separate per-guest network environments, so identical private addresses do not establish shared connectivity. A shared named NAT Network is intended to allow guest-to-guest communication without bridging guests directly onto the household LAN. Both guests are being shut down before reconfiguration. The change and connectivity test were subsequently completed; see the verification record below. No successful discovery is claimed.

The lecture introduces Netdiscover for basic device inventory and Nmap for more detailed network assessment. Netdiscover was mentioned in the lecture rather than the supplied PDF.

## Practical 01 — Lab connectivity verification (30 November 2026)

Both guests were moved from separate NAT environments to the same named VirtualBox NAT Network, with DHCP enabled. Kali and Windows subsequently reported distinct private IPv4 addresses in the same subnet. The physical laptop uses Wi-Fi and lacks an Ethernet port; VirtualBox supplies virtual Ethernet interfaces, so a physical wired connection is unnecessary for this lab. NAT Network is not a fully offline isolation boundary; keep testing limited to the authorised guests.

| Connectivity check | Initial result | Final result |
|---|---|---|
| Windows to Kali | 4/4 replies | Previously verified |
| Kali to Windows | 0/4 replies | 4/4 replies, 0% loss |

The asymmetric result was consistent with inbound firewall filtering. The contributor subsequently reported enabling an echo-request rule and demonstrated successful reverse connectivity. The full rule name was not visible in the evidence summary, so the precise rule attribution remains qualified. Keep the firewall active and restore unnecessary print-spooler permissions if changed. This illustrates that lack of ping replies does not necessarily mean a device is offline.

**Status:** Lab preparation and bidirectional connectivity complete. Netdiscover and Nmap practical execution remains pending. Original photographs remain private; no images are published in this update. Windows 11 Enterprise Evaluation has a stated 90-day evaluation period; remaining activation time is not independently verified.


---

## Completed course work — 30 November 2026

**Section 10: Network Hacking — Post-Connection Attacks — Information Gathering** is completed in the authorised VirtualBox lab. The earlier setup notes above form a historical progress log; any references to scanning as “pending” describe the state **before** the completed practicals below.

### Practical reports

1. [Practical 01 — Netdiscover](Practical-01-Netdiscover/README.md): ARP-based host discovery; 2 unique hosts shown in captured results.
2. [Practical 02 — Nmap / Zenmap](Practical-02-Nmap-Zenmap/README.md): Ping Scan, Quick Scan and Quick Scan Plus; 4 hosts discovered; port states, service identification and OS-fingerprint limitations documented.
3. [Practical 03 — Independent IIS experiment](Practical-03-IIS-HTTP-Service-Assessment/README.md): introduced a known HTTP service, verified IIS 10.0 through Nmap and cURL, stopped the service and confirmed the open tested port disappeared.

### Summary
| Phase | Windows 11 target — observations |
|---|---|
| Baseline | 100 filtered TCP ports among 100 tested, no detected open TCP port |
| IIS running | 80/tcp open; 99 other tested ports filtered; Microsoft IIS httpd 10.0; HTTP 200 OK |
| IIS stopped | 100 filtered TCP ports among 100 tested, no detected open TCP port |

The Windows-family OS guess reported 97% fingerprint similarity but carried an Nmap reliability warning; this is not a 97% probability of correct identification. The user's statement that IIS was restarted for later exercises is not supported by a final screenshot, so the restored state is not independently verified.

**Evidence status:** 17 selected screenshots are preserved in the local Section 10 ZIP and are **not yet uploaded to this public repository**. Reports describe them without presenting them as published files. The current GitHub update contains the completed Markdown documentation.

**Next:** [Section 11 — Network Hacking — Post-Connection Attacks — Man-in-the-Middle (MITM) Attacks](../11-Post-Connection-MITM-Attacks/README.md) (started 21 December 2026; theory in progress). Only owned, consented-to lab systems are in scope.
