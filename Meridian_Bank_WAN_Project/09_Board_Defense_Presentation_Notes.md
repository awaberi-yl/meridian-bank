# Board Defence — Talking Points

Structure for the presentation: **justify every hardware and protocol decision**,
in the order the Board would ask about them.

## 1. "Why hub-and-spoke, not mesh?"
- Every distance requirement is given as HQ-to-branch; there is no business
  traffic pattern requiring branch-to-branch connectivity — all banking
  transactions terminate at HQ's core servers.
- 4 links instead of 6+ for a full mesh directly serves the $15,000 budget
  constraint (fewer WAN circuits, fewer CHAP secrets to manage, fewer points of
  failure to monitor).

## 2. "Why copper serial links now, fibre later?"
- Proves the logical design (protocols, addressing, security) is correct and
  demonstrable in the classroom/lab before committing capital to CamTel fibre
  circuits.
- The upgrade path is a **physical-layer-only** change: swap DCE/DTE serial for
  fibre + SFPs, keep every OSPF, CHAP, ACL and NAT statement unchanged.

## 3. "Why VLSM instead of one flat subnet?"
- Zero address waste: each site gets exactly the block its user count and
  growth plan justifies (see the allocation table), not a wasteful one-size
  `/24` for a 15-user branch.
- Supports the mobility requirement cleanly: VLANs map to roles, not floors,
  and VLSM keeps each VLAN's subnet tight and summarisable.

## 4. "Why CHAP, and why on every link without exception?"
- It's the bank's own stated, non-negotiable requirement — Layer 2
  authentication on all inter-branch traffic.
- CHAP's periodic re-challenge (vs. PAP's one-time clear-text exchange) matters
  most on the two longest, least-controlled links (Garoua 800 km, Maroua
  1,000 km).

## 5. "Why centralise NAT/PAT at HQ instead of at each branch?"
- One Internet edge = one thing to secure, patch, and monitor, instead of five.
- Consistent with the reference telco backbone diagram, where Internet peering
  happens at a small number of core points, not at every regional site.

## 6. "How do we know this scales past 725 users?"
- The addressing plan deliberately reserves a growth block at every site
  (see `02_IP_Addressing_Scheme.md`), sized to roughly double each branch
  without renumbering.
- OSPF area 0 with route summarisation at `172.16.0.0/21` means adding a 6th
  branch is one new `/2x` allocation and one new WAN link — no redesign of the
  existing 5 sites.

## 7. "What happens if a link fails?"
- Each branch has exactly one path to HQ (by design, for cost reasons) — a WAN
  link failure isolates that branch until repaired. This is the honest
  trade-off of hub-and-spoke at this budget, and should be stated plainly:
  redundant dual-homed links for Douala (the highest-value branch, 120 users)
  would be the first upgrade recommended if the budget grows.

## 8. Anticipated hard questions

| Question | Answer |
|---|---|
| "Why no branch-to-branch ACL deny rule?" | Topology already makes it impossible; adding a redundant ACL would be config for its own sake. |
| "Why PPP and not HDLC or Frame Relay?" | PPP is the only one of the three with a standardised, secure authentication mechanism (CHAP) built in — required by the bank's own Layer 2 auth mandate. |
| "Why 10 devices in the demo, not 200?" | Device count doesn't validate a design; correctly converging protocols on a minimal topology does — full rationale in `07_Demo_Scaling_Plan.md`. |
