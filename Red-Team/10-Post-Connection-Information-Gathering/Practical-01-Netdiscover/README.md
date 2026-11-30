# Practical 01 — Discovering Devices Connected to the Same Network

Date: 30 November 2026

## Objective
Observe local asset discovery in the contributor's authorised VirtualBox laboratory.

## Theory
ARP associates IPv4 addresses with link-layer addresses on a local network. CIDR /24 denotes a 24-bit network prefix, leaving eight host bits. Discovery results are observations, not proof of a complete inventory.

## Results
Netdiscover reported Finished, six captured ARP request/reply packets, two unique hosts and 360 total bytes. One entry matches the previously verified Windows guest; the other is consistent with virtual network infrastructure but its exact role is unverified. Both vendor labels read PCS Systemtechnik GmbH. The scanning Kali guest was not listed. This is not evidence of compromise or access to any other system.

## Evidence and scope
The original photograph was reviewed in the course conversation and is not published in this update. Full MAC addresses are omitted. Testing is limited to authorised virtual lab systems. Nmap practical remains pending.
