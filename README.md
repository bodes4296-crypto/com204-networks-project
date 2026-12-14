# COM204 Networks Project

Coursework for COM204 (Computer Networks): a four-site enterprise network built in Cisco Packet Tracer.

## Topology

- One headquarters and three branch offices, four sites in total.
- Each site has a Cisco 2911 router, a Layer 3 core switch, and three access switches for HR, IT and Sales.
- Two PCs and one IP phone per department: 24 PCs and 12 IP phones across the network.
- The WAN is hub-and-spoke, with HQ as the hub.

## Addressing

- LAN plan `10.19.9.0/24`, split with VLSM: `/29` per department and per voice network, `/30` on routed links, `/28` or `/29` for management.
- VLANs: 199 HR, 200 IT, 201 Sales, 202 management, 300 voice.
- Point-to-point WAN links use `192.168.1.240/30` through `192.168.1.252/30`.

## What is configured

- Inter-VLAN routing on the multilayer core switches with SVIs, and RIPv2 between sites with automatic summarization disabled.
- A separate DHCP pool per department on each router, with `ip helper-address` on the core SVIs.
- 802.1Q trunks and redundant access-switch uplinks, with Rapid PVST preventing loops.
- Port security on PC-facing ports (one sticky MAC, restrict mode), plus PortFast and BPDU Guard.
- SSH version 2 for device administration; Telnet is not enabled.
- Three IPsec site-to-site tunnels between HQ and the branches, using ESP with AES and SHA-HMAC.
- Cisco CallManager Express on each router, serving 12 IP phones over the voice VLAN.

## Files

- `project.pkt` - the Cisco Packet Tracer topology.

## How to open

Open `project.pkt` in Cisco Packet Tracer (File > Open).

This is coursework, shared for reference.
