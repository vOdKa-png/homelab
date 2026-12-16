# homelab

My isolated practice lab for learning penetration testing, built in **VirtualBox**.
Everything here is done only against machines I own, inside this lab.

## Machines

| VM | Role | Network |
|---|---|---|
| Kali Linux | Attacker | NAT + Host-only |
| Windows | Target | Host-only |

## Network

```
          Internet
              |
         [ NAT ] (Kali only, for updates)
              |
   +----------+-----------+
   |   Host-only network  |
   |   192.168.56.0/24    |
   +----+-----------+-----+
        |           |
     [Kali]     [Windows]
```

The target never gets internet access; it only lives on the host-only network.

## Setup notes

- [ ] VirtualBox installed, Guest Additions on Kali
- [ ] Host-only adapter created (`192.168.56.0/24`)
- [ ] Snapshots taken of clean VMs before every exercise
- [ ] USB Wi-Fi adapter with monitor mode for wireless labs (planned)

## Write-ups

| # | Topic | Status |
|---|---|---|
| 01 | Lab setup and networking | ⬜ todo |
| 02 | Recon with nmap | ⬜ todo |
| 03 | Exploitation basics with Metasploit | ⬜ todo |
| 04 | Post-exploitation and privilege escalation | ⬜ todo |
| 05 | Wireless basics (aircrack-ng) | ⬜ todo |

Status: ⬜ todo · 🟡 in progress · ✅ done

## Disclaimer

This repository is for education only. The techniques here are practiced on my own
virtual machines. Never test systems you don't own or don't have written permission to test.
