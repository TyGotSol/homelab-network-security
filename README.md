# Tyriq's Homelab: Proxmox, Pi-hole DNS, and Tailscale

**Tyriq Gholston** | Raleigh, NC | Cisco CCNA (Dec 2026) | Cisco CCST Networking | CompTIA Security+ (in progress) | AAS Cybersecurity, Wake Tech

I built this homelab on a Proxmox VE server to get hands-on with the networking, DNS, and remote access work that Tier 1 NOC, Tier 1 SOC, and Associate Sales Engineer roles deal with every day. It runs Pi-hole as the DNS server for my whole home network, and Tailscale gives me secure remote access from outside my home.

> This repo is a showcase only. It has no server configs, keys, or passwords.

---

## Status at a Glance

| | What |
|---|---|
| **Currently running** | Proxmox VE host (`pve`), Pi-hole LXC container (`100 (pihole)`) as the network's primary DNS, Tailscale for remote access |
| **In progress / planned** | Samba file share, Wazuh SIEM, SSH hardening with Fail2ban, Nmap / OpenVAS vulnerability scans, scheduled backups |

---

## Architecture

Solid lines are running today. Dashed lines are planned.

```mermaid
flowchart TB
    Internet(("Internet"))
    Remote["My laptop / phone<br/>away from home"]

    subgraph Home["Home Network: 192.168.86.0/24"]
        Router["Home router<br/>DNS set to Pi-hole"]
        Devices["Home devices<br/>(phones, PCs)"]
        subgraph PVE["Proxmox VE host: pve"]
            Host["Proxmox VE host"]
            PiHole["LXC 100: Pi-hole<br/>Primary DNS"]
            Samba["Samba file share<br/>(planned)"]
            Wazuh["Wazuh SIEM<br/>(planned)"]
        end
    end

    Internet --- Router
    Router --- Devices
    Router --- Host
    Devices -- "DNS queries" --> PiHole
    Remote -. "Tailscale VPN" .-> Host
    Host -. "logs (planned)" .-> Wazuh
    PiHole -. "DNS logs (planned)" .-> Wazuh
```

*Server hardware:* Lenovo IdeaPad L340 | Intel Core i3 | 8GB DDR4-2400 RAM (planned 16GB upgrade) | NVMe SSD (OS & apps) + Seagate Expansion 8TB USB drive (`bigdrive`, media & backups) | Proxmox VE

---

## Services and Stack

| Service | What it does | Where it runs | Status |
|---|---|---|---|
| Proxmox VE | Hypervisor that hosts the lab's containers and VMs | Host `pve` | Running |
| Pi-hole | Network-wide DNS and ad blocking; set as the router's primary DNS | LXC container `100 (pihole)` | Running |
| Tailscale | Encrypted VPN for reaching the lab from anywhere | Installed on `pve` | Running |
| Samba | Shared network folder for files and video projects | [Container ID] | Planned |
| Wazuh | SIEM for log collection and alert triage | [VM or container] | Planned |
| Fail2ban | Blocks IPs after repeated failed SSH logins | [Hosts] | Planned |
| Nmap / OpenVAS | Port scans and vulnerability scans of my own lab | [Where it will run] | Planned |
| Proxmox backups | Scheduled backups of containers and VMs | Seagate Expansion 8TB USB drive (`bigdrive`) | Planned |

---

## Networking and Troubleshooting Highlights

### Case: Tailscale DNS override broke connectivity

- **Problem:** After I set Pi-hole as the router's primary DNS, I turned on Tailscale's "Override local DNS" setting. Right after that, [what stopped working, e.g. "messages and replies stopped working"].
- **What I checked:** [Which DNS settings and devices I compared, e.g. the Tailscale DNS settings, the Pi-hole IP, and the router's DNS setting]
- **Root cause:** [What was actually causing it]
- **Fix:** [What I changed to fix it]
- **What I learned:** [One or two lines, e.g. why two DNS settings can conflict and how to test DNS first when something "can't connect"]
- **Skills shown:** DNS troubleshooting, VPN configuration, checking one change at a time

### Other lab work

- **Built a virtualized server from scratch:** Installed Proxmox VE and set up containers on one machine instead of buying separate hardware for each app.
- **Ran DNS for the whole network:** Deployed Pi-hole in an LXC container and pointed the router's DNS at it, so every device on `192.168.86.0/24` uses it.
- **Set up secure remote access:** Installed Tailscale on the Proxmox host so I can reach the lab from outside my home without exposing services to the internet.

---

## Security and Hardening Checklist

**Done**
- [x] Tailscale VPN is set up for remote access to the lab

**Planned**
- [ ] Turn off SSH password login and use SSH keys only
- [ ] Add Fail2ban to block repeated failed SSH logins
- [ ] Close any router port forwards and make the Proxmox web page reachable only through Tailscale
- [ ] Deploy Wazuh and send Proxmox and Pi-hole logs to it
- [ ] Trigger a test alert (such as repeated failed SSH logins), triage it, and write up the steps
- [ ] Scan my own lab VMs and containers with Nmap / OpenVAS, fix findings, and save before-and-after notes
- [ ] Set up scheduled Proxmox backups and test a restore

---

## Screenshots and Demo

The Mermaid network diagram is already in the Architecture section above.

| Item | Link |
|---|---|
| Proxmox dashboard showing `pve` and container `100 (pihole)` | <img src="screenshots/proxmox-dashboard.png" alt="Proxmox VE Dashboard showing pve online with CPU, memory, and storage analytics" width="280"> |
| Pi-hole dashboard | <img src="screenshots/pihole-dashboard.png" alt="Pi-hole Dashboard showing 83,263 total queries, 7,972 blocked, 9.6 percent, and 87,680 domains on lists" width="280"> |
| Tailscale machines list | <img src="screenshots/tailscale-machines.png" alt="Tailscale VPN connected machines: pve, iphone182, and desktop-mf4isas" width="280"> |
| Network diagram | See the Mermaid diagram in Architecture above |
| Short walkthrough video | Video demo coming soon. |

---

## Contact

- **LinkedIn:** [linkedin.com/in/tyriq-gholston-60397a290](https://www.linkedin.com/in/tyriq-gholston-60397a290)
- **Email:** [demeatress10@gmail.com](mailto:demeatress10@gmail.com)
