# Linux Network Infrastructure & Firewall Lab

A hands-on virtualized networking environment designed to explore Linux infrastructure, network routing, firewall administration, traffic filtering, and network security.

## Overview

This project consists of a virtual network infrastructure built to study and implement networking concepts in a practical environment.

The primary objective is to understand how different network components interact, how traffic flows between network segments, and how to control communication through firewall policies.

The lab also serves as a practical environment for experimenting with Linux server administration, network troubleshooting, and infrastructure configuration.

## Objectives

- Understand network architecture and traffic flow.
- Configure and manage Linux-based infrastructure.
- Implement firewall policies using `nftables`.
- Explore routing between different network segments.
- Configure Network Address Translation (NAT).
- Implement remote administration through SSH.
- Understand stateful packet filtering.
- Validate network connectivity and firewall behavior.

## Technologies & Tools

| Technology | Purpose |
|---|---|
| Linux | Server administration |
| Debian | Main Linux environment |
| Alpine Linux | Lightweight server environment |
| nftables | Firewall and packet filtering |
| VyOS | Virtual network routing and firewalling |
| Cisco IOS | Router configuration |
| EVE-NG | Network emulation |
| KVM / QEMU | Virtualization |
| OpenSSH | Remote administration |

## Network Architecture

The lab uses multiple virtual network devices connected through different network segments.

The architecture includes:

- Virtual routers.
- Linux-based servers.
- Firewall infrastructure.
- WAN and LAN segments.
- Internal network communication.

### Network Topology

![Network Topology](docs/topology.png)

*Replace this image with the actual network topology.*

### IP Addressing

| Device / Segment | Interface | IP Address |
|---|---|---|
| Firewall | WAN | TBD |
| Firewall | SERVER | TBD |
| Router | WAN | TBD |
| Internal Network | LAN | TBD |

*Complete this table with the actual addressing scheme.*

## Implementation

### 1. Firewall Configuration

Firewall policies are implemented using `nftables`.

The configuration explores:

- Stateful packet filtering.
- Connection tracking.
- Input traffic filtering.
- Forwarded traffic filtering.
- Default-deny policies.
- Allowed IP addresses and network segments.

### 2. Network Routing

Routing is configured to allow communication between the different network segments.

Topics explored:

- Static routing.
- Default gateways.
- Inter-network communication.
- Routing table analysis.

### 3. Network Address Translation

NAT is explored to understand how private network traffic communicates with external networks.

### 4. Remote Administration

SSH is used for remote management of Linux infrastructure.

The lab explores SSH key-based authentication and remote server administration.

## Testing & Validation

Configurations are validated through practical connectivity and network behavior tests.

Examples include:

- Checking routing tables.
- Testing connectivity between network segments.
- Verifying firewall filtering behavior.
- Validating SSH access.
- Inspecting active firewall rules.
- Checking network interfaces and addressing.

Relevant commands:

```bash
ip addr
ip route
ip route get <destination>
nft list ruleset
ss -tulpn
ssh <user>@<server>
```

## Challenges & Troubleshooting

An important part of this project was troubleshooting real configuration issues.

This section will document:

- Connectivity problems.
- Routing misconfigurations.
- Firewall rule conflicts.
- SSH authentication issues.
- Network interface configuration.

## Lessons Learned

This project helped develop a better understanding of:

- How network traffic moves through different infrastructure components.
- How stateful firewalls evaluate network connections.
- How routing and firewall policies interact.
- How Linux networking tools can be used for troubleshooting.
- How to build and maintain virtualized network environments.

## Future Improvements

- Automate infrastructure deployment.
- Implement network monitoring.
- Improve configuration management.
- Expand firewall testing.
- Integrate automated validation scripts.
- Improve infrastructure documentation.

## Project Status

**Completed:** Initial lab implementation.

**Ongoing:** Documentation, testing improvements, and future infrastructure experiments.

---

*Built for educational purposes and practical experimentation with Linux infrastructure and networking.*
