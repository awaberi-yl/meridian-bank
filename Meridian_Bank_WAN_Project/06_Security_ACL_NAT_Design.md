# Security Design — CHAP, ACLs, NAT/PAT

## 1. Layer 2 Authentication — CHAP (business requirement, non-negotiable)

Every one of the 4 WAN links runs **PPP encapsulation with CHAP authentication**,
configured with `ppp authentication chap` on both the HQ and branch serial
interfaces, plus a matching `username <peer-hostname> password <secret>` pair on
each side.

**Why CHAP over PAP:**
- PAP sends the username/password in clear text, once, at link establishment —
  trivially sniffable on any tap of the serial line.
- CHAP never sends the secret itself. It uses a **three-way handshake**
  (challenge → MD5 hash response → accept/reject) and the challenge value is
  re-issued periodically during the life of the link, so a captured hash cannot
  be replayed later.
- CHAP authenticates continuously, not just at start-up, which matters on
  long-haul links like HQ–Maroua (1,000 km) that may be more exposed to
  intermediate infrastructure the bank doesn't directly control.

## 2. NAT/PAT — Internet Breakout Centralised at HQ

Only HQ has a direct Internet edge (matches the reference telco diagram, where
Internet peering happens at the core, not at each regional PE). Consequences:

- HQ's `Serial`/`GigabitEthernet0/1` interface is `ip nat outside`.
- All 9 internal subnets (HQ's 3 VLANs + 4 branches' 2 VLANs each) are `ip nat
  inside`, summarised in the `NAT-SOURCES` ACL as `172.16.0.0 0.0.7.255` — the
  entire /21 super-block from the addressing plan.
- **PAT (`overload`)** is used rather than static NAT, since the bank has (at
  most) one or a small pool of public IPs and 725 internal users — a classic
  many-to-one PAT scenario.
- Branch traffic destined for the Internet is routed to HQ over the WAN link
  (learned via OSPF default-route redistribution: `default-information
  originate` at HQ), then NAT'd at HQ's edge. Branches never need their own
  public IP or NAT table.

## 3. Access Control Lists

### a) Management-plane protection (`MGMT-VTY-FILTER`)
Applied to `line vty 0 4` on every router. Only the MGMT VLAN of that router's
own site, plus HQ's MGMT VLAN (172.16.2.0/24) for centralised NOC access, may
open an SSH session to any router. This directly enforces "the system knows
who's an authorised admin" at the device-management layer, complementing the
CHAP link authentication at the WAN layer.

### b) Data-plane filtering (`MGMT-ACCESS-ONLY`, applied on HQ's edge)
Restricts inbound SSH from the outside/Internet entirely — no router in this
design accepts management sessions from outside the bank's own address space,
CHAP notwithstanding. This is a defence-in-depth layer: even if someone spoofed
a source address in the MGMT range from outside, CHAP + the hub-and-spoke
topology mean they'd still need to be physically on a bank WAN link to reach a
router at all.

### c) Why no explicit branch-to-branch deny ACL is needed
The hub-and-spoke topology already makes branch-to-branch traffic
**topologically impossible** without transiting HQ — there is no direct
Douala–Buea link to filter. Any ACL "denying" branch-to-branch traffic would be
redundant with the physical/logical topology, so none is configured; this is
called out explicitly here so it can be defended as a **deliberate** design
choice, not an oversight, in front of the Board.

## 4. Summary Table

| Control | Enforced at | Protects against |
|---|---|---|
| CHAP (PPP) | All 4 WAN links | Unauthorised routers joining the WAN, link-layer spoofing |
| NAT/PAT | HQ Internet edge | Internal address exposure, conserves public IPs |
| MGMT-VTY-FILTER | Every router's VTY lines | Unauthorised SSH/Telnet management access |
| Native VLAN 99 hardening | Every trunk | VLAN hopping / double-tagging attacks |
| Hub-and-spoke topology | Physical/logical design | Branch-to-branch lateral movement |
