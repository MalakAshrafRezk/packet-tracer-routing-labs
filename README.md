# Packet Tracer Routing Labs (Static & RIPv2)

Two Cisco Packet Tracer enterprise network topologies comparing **Static Routing** and **Dynamic Routing (RIPv2)** over a multi-LAN, multi-WAN architecture with localized DHCP pools and centralized DNS/HTTP services (`http://www.assignment.com`).

## Repository Structure
```text
packet-tracer-routing-labs/
├── README.md
├── static-routing/
│   ├── Static_Routing.pkt
│   └── screenshots/
│       ├── dashboard-overview.png
│       ├── dashboard-subnets.png
│       └── topology-icmp.png
└── ripv2-dynamic-routing/
    ├── Dynamic_Routing_RIPv2.pkt
    └── screenshots/
        ├── dashboard-overview.png
        ├── dashboard-subnets.png
        └── topology-icmp.png
```

## Network & Addressing Overview
| Segment / Link | Subnet / Network | Default Gateway / Interfaces | Notes |
| :--- | :--- | :--- | :--- |
| **LAN 1** | `192.168.1.0/24` | `192.168.1.1` | Central services (DHCP / DNS / HTTP `192.168.1.2`) |
| **LAN 2** | `192.168.2.0/24` | `192.168.2.1` | Local DHCP (`192.168.2.2`) |
| **LAN 3** | `192.168.3.0/24` | `192.168.3.1` | Local DHCP (`192.168.3.2`) |
| **LAN 4** | `192.168.4.0/24` | `192.168.4.1` | Local DHCP (`192.168.4.2`) |
| **WAN Link 1 (R1 ↔ W)** | `10.0.0.0/8` | `10.0.0.1` / `10.0.0.2` | Serial link (`Se0/1/0`) |
| **WAN Link 2 (W ↔ R2)** | `20.0.0.0/8` | `20.0.0.1` / `20.0.0.2` | Serial links (`Se0/1/1`, `Se0/1/0`) |

## Key Differences: Static vs. RIPv2
- **Static Routing:** Manual `ip route` entries on `R1`, `W`, and `R2`; predictable paths with zero routing-protocol overhead, but requires manual updates if links change.
- **RIPv2:** Distance-vector routing with `version 2` and `no auto-summary`; supports automatic route advertisement across LANs and WAN links.

## Verification & Previews

### Static Routing
- Topology file: `static-routing/Static_Routing.pkt`
- ICMP reachability & status dashboard verified (`PC01` → `http://www.assignment.com`).

| Topology & ICMP | Dashboard Overview | Subnet Details |
| :---: | :---: | :---: |
| ![Static Topology ICMP](static-routing/screenshots/topology-icmp.png) | ![Static Dashboard Overview](static-routing/screenshots/dashboard-overview.png) | ![Static Dashboard Subnets](static-routing/screenshots/dashboard-subnets.png) |

### Dynamic Routing (RIPv2)
- Topology file: `ripv2-dynamic-routing/Dynamic_Routing_RIPv2.pkt`
- ICMP reachability & status dashboard verified (`PC01` → `http://www.assignment.com`).

| Topology & ICMP | Dashboard Overview | Subnet Details |
| :---: | :---: | :---: |
| ![RIPv2 Topology ICMP](ripv2-dynamic-routing/screenshots/topology-icmp.png) | ![RIPv2 Dashboard Overview](ripv2-dynamic-routing/screenshots/dashboard-overview.png) | ![RIPv2 Dashboard Subnets](ripv2-dynamic-routing/screenshots/dashboard-subnets.png) |
