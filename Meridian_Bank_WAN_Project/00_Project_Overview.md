# Meridian Bank — Wide Area Network Design
### Capstone Project — Phase 2 & 3 Deliverables (Logical Design & Capstone Defence)

**Role:** Lead Network Architect
**Client:** Meridian Bank
**Scope:** Interconnect Headquarters (Yaoundé) with four new branches, meet business
constraints, and defend the design in front of the "Board of Directors."

> Note: This package intentionally **excludes the Bill of Materials (Phase 1)**, which is
> produced separately. Everything here covers Phase 2 ("The Logical Build") and Phase 3
> ("The Capstone Defence") of the project brief.

---

## 1. The Five Sites

| Site | Location | Users | Role |
|---|---|---|---|
| HQ | Yaoundé | 500 | Core banking servers, 99.999% uptime target |
| Branch A | Douala | 120 | Major commercial hub |
| Branch B | Buea | 60 | Regional office |
| Branch C | Garoua | 30 | Northern gateway |
| Branch D | Maroua | 15 | Remote presence |

## 2. Site Distances (drives the physical-layer choice)

| Link | Distance |
|---|---|
| HQ – Douala | 200 km |
| HQ – Buea | 300 km |
| HQ – Garoua | 800 km |
| HQ – Maroua | 1,000 km |

## 3. Non-Negotiable Business Constraints

- Minimum throughput: **10 Mbps** to all branches.
- Total hardware budget: **$15,000 USD** (governs Phase 1 BOM, not reproduced here).
- All inter-branch traffic must be authenticated at **Layer 2 (CHAP)**.
- Longest link (HQ–Maroua): **1,000 km**.

## 4. Design Philosophy — Why Hub-and-Spoke

Every distance in the table is measured **from HQ**, and there is no requirement (or
business case) for direct branch-to-branch traffic — commercial banking traffic (deposits,
transfers, core-banking lookups) always terminates at the HQ core servers. A **hub-and-spoke
topology**, with HQ as the hub and each branch as a spoke, is therefore both the cheapest
and the most secure option:

- It minimises the number of WAN links (4, instead of 6+ for partial/full mesh).
- It naturally enforces the "all traffic touches HQ" security model the bank needs.
- CHAP authentication is only required on 4 links instead of 6+, which keeps the CHAP
  secret-management burden proportional to the $15,000 budget.

## 5. Physical Layer Decision: Copper First, Fibre Later

Per project guidance, the interconnection is built and proven **on copper** (serial
DCE/DTE links with V.35/RS-232 style cabling) before any migration to CamTel optical
fibre is considered. This mirrors real WAN engineering practice and the reference
"Backbone architecture of a Telco" diagram supplied with this project: production
telco backbones (CamTel-style) run on fibre with SFPs end-to-end, but the *logical*
protocols — PPP, CHAP, OSPF, ACLs, NAT/PAT — are identical regardless of the physical
medium. Building the demo on copper:

1. Proves the logical design (OSPF convergence, CHAP auth, ACL enforcement) independent
   of physical-layer cost.
2. Is exactly what is achievable in Packet Tracer / GNS3 for the classroom demo.
3. Leaves a clean, documented upgrade path: swap DCE/DTE serial links for CamTel
   fibre + SFP transceivers (MMF for HQ–Douala/Buea, SMF for the 800–1000 km Garoua/
   Maroua links) without touching a single OSPF or ACL statement — only Phase 1
   (BOM) and the physical cabling change.

## 6. Document Map

| File | Contents |
|---|---|
| `01_Network_Topology/topology_diagram.svg` | Visual hub-and-spoke diagram |
| `02_IP_Addressing_Scheme.md` | Full VLSM addressing plan, zero-waste |
| `03_VLAN_Design.md` | VLAN plan per site (mobility requirement) |
| `04_Router_Configurations/` | Full IOS config per router (PPP/CHAP, OSPF, NAT) |
| `05_Switch_Configurations/` | VLAN/trunk config per site switch |
| `06_Security_ACL_NAT_Design.md` | ACL & NAT/PAT design + justification |
| `07_Demo_Scaling_Plan.md` | How the 200-device design scales to a 10-device demo |
| `08_Troubleshooting_Gauntlet_Preparation.md` | Self-audit against the 3 hidden-fault categories |
| `09_Board_Defense_Presentation_Notes.md` | Talking points to justify every decision |
