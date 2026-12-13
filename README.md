# Homelab: Enterprise IT & Segmented OT Infrastructure

Continuous documentation of my homelab—evolving from a minimal setup into an enterprise-style home network featuring Active Directory, internal PKI, network-wide DNS ad-blocking, centralized file backups, and a segmented IT/OT lab.

---

## Architecture Diagram

```text
                       [ Internet / Uplink ]
                                 │
                              (WAN)
                                 ▼
+-------------------------------------------------------------------+
|  PHYSICAL DEVICE 1: Huawei B636-336 (4G CPE 5) Router             |
|  • Gateway, NAT & Wi-Fi 6 (AX3000 / WPA3)                         |
|  • 4x Gigabit Ethernet (1x LAN/WAN, 3x LAN)                       |
|  • DHCP Disabled (Delegated to AdGuard Home)                      |
+-------------------------------------------------------------------+
         │                                            │
    (Wi-Fi / LAN)                             (Gigabit Ethernet)
         │                                            │
         ▼                                            ▼
+-------------------------------+   +-------------------------------+
|  PHYSICAL DEVICE 2:           |   |  PHYSICAL DEVICE 3:           |
|  Ubuntu ThinkPad (16 GB)      |   |  Dell OptiPlex Micro (24/7)   |
|  • Daily Driver & Admin PC    |   |  Hypervisor: Proxmox VE       |
|  • Trusts Internal Root CA    |   +-------------------------------+
|  • Mounts AD SMB Backups      |                     │
|  • Manages Proxmox, AD & PKI  |                     ▼
+-------------------------------+   +=======================================================+
                                    |  IT NETWORK — Level 4 (vmbr0) [Phase 1]               |
                                    |                                                       |
                                    |  +-------------------------+   +-------------------+  |
                                    |  | LXC: AdGuard Home       |   | VM: Windows Server|  |
                                    |  | • DNS Ad-Blocking       |──►| (DC01)            |  |
                                    |  | • DHCP Server           |   | • Active Directory|  |
                                    |  | • Forwards *.lab.int    |   | • Internal AD DNS |  |
                                    |  +-------------------------+   +-------------------+  |
                                    |                                   ▲             ▲     |
                                    |  +-------------------------+      │             │     |
                                    |  | LXC: Samba File Server  |──────┘             │     |
                                    |  | • AD-Joined Storage     | (LDAP / Kerberos)  │     |
                                    |  | • Daily File Backups    |                    │     |
                                    |  +-------------------------+                    │     |
                                    |                                                 │     |
                                    |  +-------------------------+                    │     |
                                    |  | VM: Windows Server      |────────────────────┘     |
                                    |  | (CA01 — AD CS / PKI)    | (Domain Integration)     |
                                    |  | • Internal HTTPS Certs  |                          |
                                    |  +-------------------------+                          |
                                    +=======================================================+
                                                                │
                                                  (Allowed: Jump Host Only)
                                                                ▼
                                    +-------------------------------------------------------+
                                    |  VM: OPNsense Firewall [Phase 2]                      |
                                    |  • Enforces strict IT / IDMZ / OT segmentation        |
                                    |  • Blocks direct IT-to-OT & OT internet access        |
                                    +-------------------------------------------------------+
                                           │                                         │
                                  (Hop 1 & 2: Admin)                       (Isolated: No Internet)
                                           ▼                                         ▼
                            +-----------------------------+           +-----------------------------+
                            | IDMZ — Level 3.5 (vmbr1)    |           | OT LAB — Levels 1–3 (vmbr2) |
                            | [Phase 2]                   |           | [Phase 2]                   |
                            |                             |           |                             |
                            | +-------------------------+ |           | +-------------------------+ |
                            | | LXC: Jump Host          | |           | | LXC: FUXA / ScadaBR     | |
                            | | • Single-Homed          | |           | | • HMI & SCADA Dashboard | |
                            | | • SSH / Guacamole       | |           | +-------------------------+ |
                            | | • Terminates Admin      | |           |              ▲              |
                            | |   Sessions              | |           |              │ (Modbus/OT)  |
                            | +-------------------------+ |           |              ▼              |
                            +-----------------------------+           | +-------------------------+ |
                                                                      | | LXC: OpenPLC            | |
                                                                      | | • Simulated PLC         | |
                                                                      | +-------------------------+ |
                                                                      +-----------------------------+
```

---

## Physical Hardware & Component Breakdown

### 1. Huawei B636-336 (4G CPE 5) Router (Network Edge)
* **Role:** Physical network boundary, NAT, 4-port Gigabit switch (1x LAN/WAN, 3x LAN), and Wi-Fi 6 (AX3000 / WPA3) access point.
* **Key Configuration:** Built-in DHCP is disabled so that DNS and IP assignment are fully controlled by AdGuard Home on the Proxmox server. Isolates the homelab subnet from the upstream network.

### 2. Ubuntu ThinkPad — 16 GB RAM (Admin & Daily Client)
* **Role:** Daily-driver workstation and administrative terminal.
* **Integration:**
  * Configured with the homelab's internal Root CA certificate for trusted local HTTPS access.
  * Connects to the Samba file server using Active Directory credentials for daily file backups.
  * Used to manage Proxmox VE, Windows Server VMs, and Git documentation.

### 3. Dell OptiPlex Micro — 16 GB RAM (24/7 Proxmox VE Host)
* **Role:** Low-power, always-on bare-metal hypervisor running all IT services and virtualized security zones.
* **Phase 1 Workloads (IT Network — `vmbr0`):**
  * **Active Directory (`DC01`):** Windows Server VM managing domain identities, authentication, and internal DNS (`lab.internal`).
  * **Internal PKI (`CA01`):** Windows Server VM running AD CS to issue valid TLS/SSL certificates for internal web interfaces and services.
  * **AdGuard Home:** Lightweight Linux container providing network-wide ad blocking and DHCP, forwarding local domain queries to `DC01`.
  * **Samba File Server:** AD-joined Linux container providing centralized SMB shares for daily backups.
* **Phase 2 Workloads (IDMZ & OT Lab — `vmbr1` & `vmbr2`):**
  * **OPNsense Firewall:** Virtual firewall enforcing strict Purdue Model segmentation—blocking direct IT-to-OT traffic and blocking OT internet access.
  * **IDMZ Jump Host:** Single-homed Linux container inside `vmbr1` that terminates all administrative sessions before pivoting into OT.
  * **OT Environment:** Isolated virtual network (`vmbr2`) running **OpenPLC** and **FUXA/ScadaBR** to simulate industrial control systems.

---

## Repository Structure

```text
homelab/
├── README.md                  # Architecture overview, hardware inventory, and roadmap
├── .gitignore                 # Excludes private keys, certificates, credentials, and backups
├── 01-it-network/             # AD, PKI (AD CS), AdGuard Home, and Samba configs
├── 02-idmz-firewall/          # OPNsense firewall rules and Jump Host setup (Phase 2)
├── 03-ot-lab/                 # OpenPLC and HMI/SCADA documentation (Phase 2)
└── troubleshooting/           # Documented issues, root causes, and fixes
```

---

## Roadmap

- [x] Define network architecture and hardware layout
- [ ] **Phase 1:** Deploy Proxmox VE on Dell OptiPlex Micro
- [ ] **Phase 1:** Configure AdGuard Home (DHCP + DNS ad-blocking) and disable Huawei DHCP
- [ ] **Phase 1:** Deploy Active Directory (`DC01`) and integrate DNS forwarding
- [ ] **Phase 1:** Deploy Internal PKI (`CA01`) and distribute Root CA to Ubuntu ThinkPad
- [ ] **Phase 1:** Deploy AD-joined Samba file server for automated backups
- [ ] **Phase 2:** Deploy OPNsense firewall and create isolated `vmbr1` (IDMZ) and `vmbr2` (OT) bridges
- [ ] **Phase 2:** Deploy single-homed IDMZ Jump Host and virtual OT stack (OpenPLC + FUXA)

---

## Security & Sanitization Note

All private keys (`.key`, `.pfx`, `.p12`, `.pem`), passwords, real tokens, and backup data are strictly excluded via `.gitignore`. All IP addresses and domains documented in this repository belong to a private, non-routable local network.
