# Network Architecture

## 1. Overview

The infrastructure consists of a virtualized network environment built using EVE-NG.

It contains multiple network segments connected through Cisco routers, with a dedicated Ubuntu Server acting as the central firewall.

## 2. Network Segmentation

| Segment    | Network          | Purpose                     |
| ---------- | ---------------- | --------------------------- |
| LAN-A      | 192.168.10.0/24  | User network A              |
| LAN-B      | 192.168.20.0/24  | User network B              |
| DMZ        | 10.10.20.0/24    | Server network              |
| WAN        | 192.168.100.0/24 | External connectivity       |
| Management | 192.168.1.2/32   | Firewall, Server management |
|            |                  |                             |

## 3. Core Components

- **R-WAN:** Central router connecting the LAN routers, firewall and external network.
- **R-LAN-A:** Router responsible for LAN-A.
- **R-LAN-B:** Router responsible for LAN-B.
- **FW-DC:** Ubuntu Server running nftables, responsible for traffic filtering and NAT.
- **Chat-Server:** Linux server hosting the C++ TCP application, DNS, and DHCP.

## 4. Firewall Architecture

The firewall uses nftables to control incoming, outgoing and forwarded network traffic.

Its responsibilities include:

- Stateful packet filtering.
- Connection tracking.
- Traffic filtering between network segments.
- DNAT and SNAT.
- Port forwarding.
- Logging and rate limiting.
- Dedicated ip to management

## 5. Traffic Flow

### Internal network to DMZ

Traffic originating from LAN-A or LAN-B reaches R-WAN and is forwarded toward the firewall.

The firewall evaluates the traffic according to its configured policies before allowing communication with the DMZ server.

### External network to DMZ

External connections reach R-WAN through the EVE-NG cloud interface.

Port forwarding directs the intended TCP traffic through the firewall toward the Chat-Server.

## 6. Network Diagram

![Network Topology](docs/topology.png)
