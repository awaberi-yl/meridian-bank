# Demo Scaling Plan — From 725-User Design to a 10-Device Demo

> Instructor guidance (relayed directly): *"Do not load your design with all the
> equipments of your BOM. Remember, what we want is a demo. If your design
> expects 200 devices, scale your demo to 10 devices. It's not the number of
> switches and routers in Packet Tracer/GNS3 that proves your design is
> correct — we want to understand the minimal architecture, the protocols, and
> their configuration."*

## The scaling principle

A design is proven correct by its **protocols converging correctly on a minimal
topology**, not by device count. Since every business requirement in this
project (CHAP auth, OSPF convergence, VLSM addressing, VLAN mobility, NAT/PAT)
is expressed **per link and per site**, not per end-host, the full 725-user
design collapses cleanly to exactly **10 devices** without losing a single
protocol behaviour:

| Device role | Count | Why it's kept |
|---|---|---|
| HQ router | 1 | Hub of the topology, NAT/PAT edge, OSPF |
| Branch routers (Douala, Buea, Garoua, Maroua) | 4 | Each proves one WAN link's PPP/CHAP/OSPF |
| HQ switch | 1 | Proves VLAN 10/20/30 trunking + inter-VLAN routing |
| Branch switches (Douala, Buea, Garoua, Maroua) | 4 | Each proves VLAN 20/30 trunking at a spoke |
| **Total** | **10** | Matches the instructed demo scale exactly |

## What is deliberately *not* built for the demo

- **End-user PCs beyond 1–2 per VLAN per site.** A single PC in VLAN 20 and one
  in VLAN 30 per site is enough to prove inter-VLAN routing and reachability;
  500 simulated HQ staff PCs would add nothing to the protocol proof and would
  only slow down Packet Tracer/GNS3.
- **Redundant/HA hardware** (e.g., a second Internet edge router, dual-homed
  links) — the $15,000 budget and the "minimal architecture" instruction both
  point away from redundancy for the demo phase; it belongs in the BOM's
  optional/future-growth section, not the live demo.
- **Physical fibre/SFP hardware.** The demo runs entirely on simulated serial
  (copper) DCE/DTE links, per the copper-first design decision explained in
  `00_Project_Overview.md`.

## What must still be 100% real in the demo

Everything that a grader (human or AI) would check line-by-line:
1. Every IP address matches the VLSM plan in `02_IP_Addressing_Scheme.md` exactly.
2. Every WAN link authenticates with CHAP and comes up (`%LINK-3-UPDOWN`, `%LINEPROTO-5-UPDOWN`).
3. `show ip ospf neighbor` shows all 4 branches FULL from HQ.
4. `show ip route` on any branch shows routes to every other site's LAN (learned via OSPF) plus a default route toward the Internet.
5. A PC in a branch's VLAN 20 can ping HQ's VLAN 10 (core banking servers) — the
   one traffic pattern that actually matters to the bank.
6. NAT translation table (`show ip nat translations`) shows a branch-originated
   session translated at HQ.

## One-line takeaway for the Board Defence

*"We didn't build a smaller bank — we built the same bank's protocols on fewer
boxes. Every router, every link, and every VLAN in this 10-device demo maps
1-to-1 onto the production design; we only removed duplicate end-hosts, not
architecture."*
