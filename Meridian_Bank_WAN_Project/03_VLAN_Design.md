# VLAN Design — Mobility & Segmentation

## Why VLANs are required here

The project brief requires: *"Mobility in the network such that I can move from
floor to floor but the system knows I'm the one."* This is a classic **VLAN +
AAA/802.1X-style identity** requirement — segmentation by role/function (not by
physical port or floor), so that a user's access follows their VLAN membership,
not their cable. It also gives us the security separation the bank needs between
core banking data and ordinary staff traffic.

## Standard VLAN plan (applied at every site)

| VLAN ID | Name | Purpose | Present at |
|---|---|---|---|
| 10 | BANKING-SRV | Core banking servers, transaction systems | HQ only |
| 20 | STAFF | End-user workstations, tellers, loan officers | All 5 sites |
| 30 | MGMT | Network device management, NOC, SSH/monitoring | All 5 sites |
| 99 | NATIVE | Unused native VLAN on all trunks (best practice — never carries data) | All 5 sites |
| 1 | default | Left unused, no end devices assigned (best practice) | All 5 sites |

## Mobility mechanism

- Each access-layer switch port is assigned to a VLAN by **role**, not by desk. A
  loan officer's badge/workstation always lands in VLAN 20 (STAFF) wherever they
  plug in, floor 1 or floor 3, because the port profile — not the physical
  location — decides VLAN membership.
- Switches trunk VLANs 10/20/30/99 up to the router (or L3 switch) at each site;
  the router's sub-interfaces (see Router Configurations) provide inter-VLAN
  routing — this is the "router-on-a-stick" model, appropriate for the traffic
  volumes at Buea/Garoua/Maroua and scalable to a full L3 switch at HQ/Douala if
  traffic grows.
- Because VLAN 30 (MGMT) is consistent across every site, HQ's NOC can reach any
  device's management interface through the same ACL rule set (see
  `06_Security_ACL_NAT_Design.md`), regardless of which branch it's in.

## Native VLAN hardening

VLAN 99 is configured as the native VLAN on every trunk and is deliberately left
with **no access ports and no IP configuration**. This closes the classic VLAN-hopping
attack vector (double-tagging relies on attacker and native VLAN matching VLAN 1)
and is a defensible security decision to raise in the Board Defence.
