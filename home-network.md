---
layout: default
last_updated: 2026-12-14
---

[← Back to Home](./index.md)

# Home Network & Home Lab

This page outlines the design of my home network (SmittyNet) and the home lab that runs inside it. The interactive diagram below shows how Internet traffic from Starlink passes through an OPNsense firewall into the core MikroTik network, and how that network connects the lab platforms: the Proxmox cluster, the TrueNAS SCALE server, the Einstein GPU server, and the Raspberry Pi infrastructure services.

<div class="diagram-embed">
  <iframe
    src="./diagrams/homelab/homelab-overview.html?present=1"
    title="SmittyNet Home Lab Overview (interactive diagram)"
    loading="lazy"
    style="display: block; width: 100%; max-width: 1256px; aspect-ratio: 1256 / 944; height: auto; margin: 0 auto; border: 0; border-radius: 8px;"
  ></iframe>
</div>

*Click any component for details. Platforms tagged "drilldown" open a detail view of their workloads. [Open the diagram full screen](./diagrams/homelab/homelab-overview.html), or jump straight to the [Proxmox](./diagrams/homelab/homelab-proxmox.html), [TrueNAS](./diagrams/homelab/homelab-truenas.html), or [Raspberry Pi](./diagrams/homelab/homelab-pis.html) views. Diagrams built with [Archify](https://github.com/tt-a1i/archify).*

---

## Home Network (SmittyNet)

SmittyNet provides the core network services for the house and the lab. It includes the OPNsense edge firewall and VPN, the MikroTik L3 switching fabric with its DMZ and VLAN firewalling, and wireless management using MikroTik’s CAPsMAN.

### Core Components

- OPNsense firewall (SmittyNet-FW1) between the Starlink uplink and the core network: perimeter firewall and WireGuard VPN for remote access
- MikroTik CRS switches (L2/L3 switching and inter-VLAN routing)
- DMZ firewall on SmittyNetL3-Sw1 between the core and SmittyNet-FW1
- VLAN firewalling on SmittyNetL3-Sw1 that limits untrusted VLANs (VLAN 22 IoT/utility, VLAN 23 guest, and VLAN 24 media) to Internet access only, with no access to other internal VLANs
- CAPsMAN for centralized AP control
- Trunked VLANs to Proxmox nodes and TrueNAS
- VLAN Segmentation for management, servers, IoT, media, and user devices

### VLAN Layout

| VLAN | Purpose |
|------|---------|
| 10 | Network Management (Switches, Routers, APs, etc.); Native VLAN for trunking |
| 20 | Client Devices (Desktops, Laptops, SmartPhones, etc.) |
| 21 | Servers (Proxmox Hosts, Linux Servers, TrueNAS Server, etc.) |
| 22 | IoT / Utility Devices (Home Appliances, Smart Thermostat, Cameras, etc.) |
| 23 | Guest Devices |
| 24 | Media Devices (Fire TVs, Roku TVs, Amazon Echo Devices, etc.) |

This structure keeps traffic organized and provides clear separation between trusted and untrusted devices.

### Wireless (CAPsMAN)

CAPsMAN manages SSIDs, security settings, channel assignments, and power levels for all access points. VRRP is configured for the controller IP to keep AP management available during maintenance on my MikroTik CRS switches.

<iframe
  src="./diagrams/homelab/wireless-capsman.html?present=1"
  title="SmittyNet Wireless: CAPsMAN with VRRP (interactive diagram)"
  loading="lazy"
  style="display: block; width: 100%; max-width: 1354px; aspect-ratio: 1354 / 626; height: auto; margin: 0 auto; border: 0; border-radius: 8px;"
></iframe>

*[Open the wireless diagram full screen](./diagrams/homelab/wireless-capsman.html).*

---

## Home Lab

The home lab sits on top of SmittyNet and provides compute and storage for development work, local AI inference, agent workloads, PKM automation, and general experimentation. Workloads are spread across four platforms: a Proxmox cluster, a TrueNAS SCALE server, a dedicated GPU server for local inference, and a set of Raspberry Pis that run the core infrastructure services.

### Proxmox Cluster

A three-node Proxmox VE cluster (SmittyNet-PVE-1, -2, and -3) runs general-purpose LXC containers and VMs.

| Host | Type | Role |
|------|------|------|
| Shockwave | VM | Agent HQ, my self-hosted multi-agent platform |
| Brainstorm | VM | Build host for Agent HQ |
| Runamuck & Runabout | VMs | Samba Active Directory (ad.home.arpa) |
| Teletraan | LXC | Language tools |
| Homarr | LXC | Homarr launchpad |
| Vectorsigma | LXC | Dashboards |
| Alphatrion | LXC | Observability |
| Grapple | LXC | Homelable |
| Hound | LXC | Scanopy network discovery |
| Overlord | LXC | Technitium DNS backups |
| Rustbucket | LXC | Oxidized network config backups |

### Storage and Platform Services (TrueNAS SCALE)

TrueNAS SCALE (Reboot) provides ZFS-backed storage for the lab and now hosts a growing set of storage-adjacent apps, containers, and VMs.

Storage capabilities include:
- ZFS pools and datasets  
- Snapshots and replication  
- NFS/iSCSI exports to Proxmox  

Workloads hosted on TrueNAS:

| Host | Type | Role |
|------|------|------|
| Jellyfin | App | Media server |
| MinIO & MinIO Console | App | S3-compatible object storage |
| Gitgard | Container | Git repositories |
| Blurr | Container | Gitea runner |
| Rewind | Container | Proxmox host backups |
| Ravage | Container | Physical host backups |
| Wheeljack | VM | Gitea runner |
| Ironhide | VM | Web and TFTP server |
| Ratchet | VM | Harbor container registry |

### Local AI Inference (Einstein)

Einstein is a dedicated physical server for local LLM inference, with an NVIDIA GeForce RTX 5060 Ti (16 GB GDDR7) and 32 GB of DDR5 RAM. It runs [Basalt](https://github.com/jesdga95/basalt), a local inference engine built for NVIDIA Blackwell GPUs that serves models over OpenAI- and Anthropic-compatible APIs. It currently serves Inkling 2 Mini, Gemma 4, and Qwen 4. Basalt replaced my earlier Ollama and Open WebUI setup.

### Infrastructure Services (Raspberry Pi)

Core infrastructure services run on dedicated Raspberry Pi 5s, so DNS, DHCP, certificates, and monitoring stay independent of the virtualization stack and keep working during Proxmox or TrueNAS maintenance.

| Host | Services |
|------|----------|
| Primus | Technitium DNS and Kea DHCP |
| Uatu | Zabbix monitoring, plus ntopng and netflow2ng for NetFlow analysis |
| Perceptor | Graylog centralized logging, OpenTelemetry, Arize Phoenix (LLM tracing and evaluation), and Mosquitto MQTT |
| Hades | step-ca certificate authority (ACME) |
| WPSD | DMR hotspot for amateur radio |

The Pis participate in the same VLAN segmentation model as the rest of the lab.

### Docker Applications

| Application(s) | Purpose | Repo |
|----------------|---------|------|
| ntopng & netflow2ng | network observability utilizing netflow | [Github](https://github.com/Smittyman50/ntopng-netflow2ng-homelab) |

---

## Automation

Automation in the lab uses:
- **Terraform** for provisioning resources  
- **Ansible** for configuring hosts and services  
- **Python** for utility tooling and workflow automation  

Infrastructure changes are executed through a CI/CD pipeline backed by self-hosted Gitea runners (Blurr and Wheeljack), with container images stored in a private Harbor registry. Code commits trigger automated workflows that perform Terraform plan/apply operations and Ansible playbook runs, enabling repeatable, version-controlled builds of VMs, containers, and services across the lab. This approach mirrors enterprise DevOps practices while maintaining full control over the toolchain and execution environment.

More detailed examples are available on the **[Network Design & Automation](./network-automation.md)** page.

<div class="page-footer">
  <a class="page-back" href="{{ '/' | relative_url }}">← Back to Home</a>
  <span class="page-updated">
    Last updated: {{ page.last_updated }}
  </span>
</div>
