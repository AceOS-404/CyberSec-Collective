# Practical 03 — Independent Experiment: IIS HTTP Service and Attack Surface Reduction

**Date:** 30 November 2026 · **Contributor:** AceOS · **Status:** Completed experiment; final IIS restart not evidenced

## Why I performed this experiment
The instructor demonstrated services on real devices, but my isolated VirtualBox lab initially showed **no open ports among the 100 common TCP ports scanned on Windows**. I wanted reproducible evidence that I could identify an actual service and software version, so I independently installed Microsoft Internet Information Services (IIS) on my **own disposable Windows 11 virtual machine**. This was an extension of the course, **not** a reproduction of the instructor's iPhone SSH example.

## Authorised environment
Windows 11 Enterprise Evaluation VM (`10.0.2.3`) and Kali VM (`10.0.2.15`) on the same named VirtualBox NAT Network (`10.0.2.0/24`). The physical router was not reconfigured, no internet-facing port forwarding was set up, and no external targets were scanned. Note that NAT Network can still allow outbound traffic; it is not fully disconnected from the internet.

## Procedure and evidence
1. **Baseline:** Zenmap Quick Scan and Quick Scan Plus reported `100 filtered TCP ports` for Windows, with no open tested port.
2. **Enable a deliberately known service:** On Windows 11, open **Turn Windows features on or off**, select **Internet Information Services**, confirm installation completes.
3. **Check local operation:** The default IIS welcome page loaded at `http://127.0.0.1` on Windows.
4. **Check remote operation:** From Kali's browser, the same page loaded at `http://10.0.2.3`, establishing HTTP connectivity between the VMs.
5. **Repeat discovery:** All three Zenmap profiles were repeated. Ping Scan still found four hosts (3.06 s). Quick Scan found `80/tcp open http` on Windows (16.68 s). Quick Scan Plus identified `Microsoft IIS httpd 10.0` and produced a Windows-family fingerprint guess with reported 97% similarity, while warning OS matching was unreliable under the available test conditions.
6. **Independent HTTP verification:** From Kali, run:
   ```bash
   curl -I http://10.0.2.3
   ```
   The screenshot shows `HTTP/1.1 200 OK`, `Server: Microsoft-IIS/10.0`, `Content-Type: text/html`, and `Content-Length: 696`. The `Server` header independently corroborates the service/version label. HTTP (rather than HTTPS) is unencrypted and is intended here only for the training lab.
7. **Remediation simulation:** In Windows, run `services.msc`, locate **World Wide Web Publishing Service**, and **Stop** it (do not uninstall IIS). Repeat the Quick Scan and Quick Scan Plus. The Windows target reverted to `100 filtered TCP ports` and no detected open port within the 100 tested.
8. **Restoration:** The student reported restarting the service after testing, but **no final screenshot confirming HTTP or Nmap results after restart** was supplied. This is noted as unverified rather than marked as independently evidenced.

## Before / during / after
| Windows 11 (`10.0.2.3`) | Before IIS | IIS running | IIS stopped |
|---|---|---|---|
| TCP 80 | Filtered | **Open** | Filtered |
| Open TCP ports among 100 tested | 0 | **1** | 0 |
| Filtered TCP ports among 100 tested | 100 | **99** | 100 |
| HTTP service found | No | **Microsoft IIS httpd 10.0** | No |
| Operating system guessed | Inconclusive | Windows-family 97% fingerprint similarity, with warning | Inconclusive |

**Security interpretation:** Stopping an unnecessary server reduces its observable network-facing attack surface. Neither a reachable port nor a product version proves that an exploitable vulnerability is present. Scanning was observational only; no access beyond viewing the default IIS page was attempted.

## Reproduction and cleanup
These steps apply **only** to an explicitly owned or authorised lab. To revert when not actively testing, stop the World Wide Web Publishing Service; avoid exposing the VM to a bridged production LAN or internet port forwarding. Keep firewall enabled; allow only required traffic within the authorised lab. A VirtualBox snapshot enables recovery from configuration changes.

## Evidence inventory (local archive, not yet pushed)
- `01-enable-iis.jpg` — Windows feature selected
- `02-install-complete.jpg` — completed installation
- `03-local-http.jpg` — IIS page from Windows localhost
- `04-remote-http.jpg` — IIS page loaded from Kali
- `05-ping.jpg` — follow-up host discovery
- `06-quick.jpg` — port 80 newly visible
- `07-quick-plus.jpg` — IIS/version identification
- `08-http-headers.jpg` — `curl -I` server headers
- `09-service-running.jpg` — web publishing service started
- `10-service-stopped.jpg` — web publishing service stopped
- `11-quick-retest.jpg` — no open tested port after stop
- `12-plus-retest.jpg` — repeat service/OS scan after stop

Original photographs have not been uploaded to this public repository; redact device identifiers and any personal information before publication.
