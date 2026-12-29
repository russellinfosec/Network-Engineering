# Routing & Switching — Multi-Site Office Network

**Skill demonstrated:** VLAN segmentation, inter-VLAN routing and OSPF between two sites
**Status:** 🔨 In progress
**Tech:** Cisco Packet Tracer, VLANs, inter-VLAN routing, OSPF

## Objective
A two-site office network in Cisco Packet Tracer. Each site separates Staff
(VLAN 10) from Guests (VLAN 20), routes between VLANs with router-on-a-stick,
and connects to the other site using OSPF area 0.

Why it matters for cybersecurity: segmentation is a core security control.
You cannot defend a network you cannot segment, route and verify. This lab
also directly supports CCNA routing and switching objectives.

## Topology
_Diagram image or description goes here (save as `topology.png`)._

## IP addressing plan
| Device | Interface / role | IP / mask | VLAN | Gateway |
|--------|------------------|-----------|------|---------|
| R1 (Site A) | G0/0.10 subinterface | 192.168.10.1/24 | 10 Staff | — |
| R1 (Site A) | G0/0.20 subinterface | 192.168.20.1/24 | 20 Guest | — |
| R1 (Site A) | G0/1 to R2 | 10.0.0.1/30 | WAN | — |
| A-PC1 / A-PC2 | Staff PCs | 192.168.10.11–12/24 | 10 Staff | 192.168.10.1 |
| A-PC3 / A-PC4 | Guest PCs | 192.168.20.11–12/24 | 20 Guest | 192.168.20.1 |
| R2 (Site B) | G0/0.10 subinterface | 192.168.30.1/24 | 10 Staff | — |
| R2 (Site B) | G0/0.20 subinterface | 192.168.40.1/24 | 20 Guest | — |
| R2 (Site B) | G0/1 to R1 | 10.0.0.2/30 | WAN | — |
| B-PC1 / B-PC2 | Staff PCs | 192.168.30.11–12/24 | 10 Staff | 192.168.30.1 |
| B-PC3 / B-PC4 | Guest PCs | 192.168.40.11–12/24 | 20 Guest | 192.168.40.1 |

## Build checklist
- [ ] Two sites, each with a router, switch and four PCs
- [ ] VLAN 10 (Staff) and VLAN 20 (Guests)
- [ ] Inter-VLAN routing with router-on-a-stick
- [ ] OSPF area 0 between sites
- [ ] Cross-site ping verified; `show ip route` captured

## Key configurations / code
_Paste the important, explained configs or code here — no passwords or secrets._

## Verification tests
| Test | Expected | Actual | Pass? |
|------|----------|--------|-------|
|      |          |        |       |

## Problems encountered & fixes
| Symptom | Cause | Evidence | Fix | Verified by |
|---------|-------|----------|-----|-------------|
|         |       |          |     |             |

## Concepts I can now explain
- [ ] Switching vs routing
- [ ] VLANs, access/trunk ports, 802.1Q
- [ ] Subinterfaces
- [ ] Subnetting & default gateways
- [ ] OSPF adjacency and route selection

## Evidence checklist
- [ ] Topology diagram
- [ ] Screenshots of verification output
- [ ] Config / code files
- [ ] Test results

## What I'd improve next
_
