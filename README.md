# SecureCampusNet

**Design and Implementation of a Secure, Segmented College Network Using VLAN, VLSM, DHCP, ACL, and Port Security in Cisco Packet Tracer**

Final Year Project — BS Computer Science, University of Science and Technology Bannu

---

## Overview

SecureCampusNet redesigns a flat, unsegmented 13-department college network into a secure, segmented enterprise-style network. The project addresses broadcast-domain exposure, lack of departmental security boundaries, and inefficient IP allocation by implementing VLAN segmentation, VLSM addressing, Inter-VLAN routing, centralized DHCP, Access Control Lists, SSH remote management, and Port Security — all designed, built, and tested in Cisco Packet Tracer.

## Network Architecture

- **1 Router** — internet-facing gateway
- **1 Layer 3 Core Switch (Cisco 3560)** — Inter-VLAN routing, 13 VLAN interfaces (SVIs)
- **4 Layer 2 Access Switches (Cisco 2960)** — grouping 13 departments
- **25 end devices** (24 PCs + 1 DHCP server)

| Access Switch | Departments (VLANs) |
|---|---|
| Switch1 | Computer Science (10), Computer Lab (20) |
| Switch2 | Mathematics (30), Physics (40), Chemistry (50) |
| Switch3 | Botany (60), Zoology (70), Urdu (80), Political Science (90), HPE (100) |
| Switch4 | Administration (110), Library (120), Server Room (130) |

## Features Implemented

- ✅ VLAN segmentation (13 VLANs) with VLSM-based IP addressing
- ✅ Inter-VLAN routing on a Layer 3 Core Switch
- ✅ Centralized DHCP with relay (`ip helper-address`) across 10 VLANs
- ✅ Extended ACL protecting the Administration department
- ✅ SSH remote management (RSA key-based authentication)
- ✅ Port Security (sticky MAC binding) on all 24 access ports
- ✅ Unused port hardening (administratively disabled)
- ✅ MOTD security banners on all switches

## Testing Performed

| Test | Result |
|---|---|
| Same-VLAN connectivity | ✅ Success (TTL=128) |
| Cross-VLAN connectivity (Inter-VLAN routing) | ✅ Success (TTL=127) |
| DHCP lease across departments | ✅ Verified |
| ACL enforcement (block non-Admin → Admin) | ✅ Blocked as designed |
| ACL enforcement (Admin → others) | ✅ Allowed after echo-reply fix |
| SSH remote login | ✅ Verified |
| Port Security violation (unauthorized device) | ✅ Detected, port shut down |
| Port Security recovery | ✅ Restored to normal operation |
| Broadcast domain trace (Simulation Mode) | ✅ Confined to originating VLAN |
| Trunk link failure and recovery | ✅ Auto-recovered after reconnect |

Full details, including a discovered stateless-ACL issue and a VLAN-misassignment fault, are documented in the [troubleshooting log](docs/Proposal_Report.docx).

## Repository Structure

```
SecureCampusNet/
├── README.md
├── SecureCampusNet.pkt          # Cisco Packet Tracer project file
├── docs/
│   ├── Proposal_Report.docx     # Full project report
│   └── Network_Diagram.png      # Topology diagram
├── configs/
│   ├── core-switch.txt
│   ├── switch1.txt
│   ├── switch2.txt
│   ├── switch3.txt
│   └── switch4.txt
└── screenshots/
    └── (testing evidence)
```

## IP Addressing Summary (VLSM)

| VLAN | Department | Network | Mask | Gateway |
|---|---|---|---|---|
| 10 | Computer Science | 192.168.10.0 | /26 | 192.168.10.1 |
| 20 | Computer Lab | 192.168.10.64 | /27 | 192.168.10.65 |
| 30 | Mathematics | 192.168.10.96 | /27 | 192.168.10.97 |
| 40 | Physics | 192.168.10.128 | /27 | 192.168.10.129 |
| 50 | Chemistry | 192.168.10.160 | /27 | 192.168.10.161 |
| 60 | Botany | 192.168.10.192 | /28 | 192.168.10.193 |
| 70 | Zoology | 192.168.10.208 | /28 | 192.168.10.209 |
| 80 | Urdu | 192.168.10.224 | /28 | 192.168.10.225 |
| 90 | Political Science | 192.168.10.240 | /28 | 192.168.10.241 |
| 100 | HPE | 192.168.11.0 | /28 | 192.168.11.1 |
| 110 | Administration | 192.168.11.16 | /28 | 192.168.11.17 |
| 120 | Library | 192.168.11.32 | /28 | 192.168.11.33 |
| 130 | Server Room | 192.168.11.48 | /29 | 192.168.11.49 |

## Tools Used

- Cisco Packet Tracer
- Cisco IOS (Router, Layer 3 Switch, Layer 2 Switches)

## Author

**Fahd Khan**
BS Computer Science, Final Year — University of Science and Technology Bannu

## License

This project is shared for academic and portfolio purposes.
