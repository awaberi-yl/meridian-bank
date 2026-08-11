# Troubleshooting Gauntlet Preparation (Week 10)

The instructor will inject **3 hidden faults** during the defence. This document
is a self-audit: for each announced fault category, it states exactly what
"healthy" looks like in *this specific design*, and the command sequence to
prove it, so the fault can be found fast under exam pressure.

## Fault 1 — Clock rate removed on a DCE interface

**Where it can happen:** any of HQ's 4 serial interfaces (S0/0/0, S0/0/1,
S0/1/0, S0/1/1) — HQ is the DCE end on every link in this design (see
`04_Router_Configurations/HQ_Router.txt`).

**Symptom:** `show interfaces serial X` shows `Serial X is up, line protocol is
down` on the DCE side, and the same on the DTE (branch) side. `show controllers
serial X` on the suspect interface will show `DCE cable` but a clock rate that
doesn't match what's configured (or a missing `clock rate` line entirely).

**Fix:** re-apply `clock rate 128000` under the affected HQ serial interface —
this design standardises every link at 128000, so there's only one number to
remember.

**Verification:** `show ip ospf neighbor` should show that branch back in FULL
state within ~40 seconds (OSPF hello/dead timers) once the link protocol comes
up.

## Fault 2 — CHAP secret changed on one router

**Where it can happen:** any `username <peer> password ...` line, on either end
of any of the 4 WAN links.

**Symptom:** `%LINEPROTO-5-UPDOWN: ... changed state to down` repeating in a
loop, plus `debug ppp authentication` (if allowed) showing a CHAP failure
message. `show interfaces serial X` shows line protocol flapping or down while
the physical layer (`Serial X is up`) is fine — this is the tell that
distinguishes it from Fault 1.

**Fix:** Compare the `username` line on both peers — they must match exactly
(case-sensitive), e.g. HQ must have `username DOUALA-RTR password ...` and
Douala must have the identical secret under `username HQ-RTR password ...`.
Reference secrets are listed per-link in each router config file in
`04_Router_Configurations/`.

**Verification:** line protocol comes up immediately; `show ip ospf neighbor`
re-establishes.

## Fault 3 — OSPF network statement missing on a branch

**Where it can happen:** any branch router's `router ospf 1` block — most
likely the branch's own LAN `network` statement (VLAN 20 or VLAN 30 subnet),
since that's the line a stressed student is most likely to mistype during the
Week 9 build-off.

**Symptom:** The WAN link is up, CHAP is fine, but that branch's LAN subnet is
*missing* from `show ip route` on HQ and every other branch — while the branch
itself can still reach HQ (because the WAN /30 network statement is still
present). This is the tell: **WAN reachable, but that branch's LAN
unreachable from elsewhere.**

**Fix:** re-add the missing `network <subnet> <wildcard> area 0` line, matching
exactly what's documented for that site in `04_Router_Configurations/`. Get the
wildcard mask right — it's the inverse of the subnet mask from
`02_IP_Addressing_Scheme.md` (e.g. Garoua's VLAN20 /27 → wildcard `0.0.0.31`).

**Verification:** `show ip route ospf` on HQ shows an `O` route to the
previously-missing subnet within seconds (no link renegotiation needed, since
OSPF is already up — this is the fastest fault of the three to fix once found).

## Fast diagnostic order (recommended, works for any of the 3 faults blind)

1. `show ip interface brief` on all 5 routers — catches obviously down interfaces.
2. `show ip ospf neighbor` on HQ — catches Faults 1 & 2 immediately (missing/flapping neighbor).
3. If all 4 neighbors show FULL but a route is missing → it's Fault 3, go straight to that branch's `router ospf 1` config.
4. If a neighbor is missing/down → `show controllers serial` (Fault 1: clock rate) vs. `show interfaces serial` protocol flapping (Fault 2: CHAP).

## The dependency question (from the Challenge slide)

*"Can you fix a Layer 3 (OSPF area mismatch) error if the physical Layer 1 link
is also broken (fiber/cable cut)?"*

**No.** OSPF is a Layer 3 process that depends on a working Layer 2 adjacency,
which itself depends on a working Layer 1 physical link. Fixing the OSPF area
number on both routers changes nothing if the interfaces never come up to
`line protocol is up` in the first place — there is no IP-layer exchange
possible over a link with no physical signal. **Layer 1 must be restored
first**; only once `show interfaces` shows both "up/up" does an OSPF
configuration fix have anything to act on. This is the general principle
behind the entire Knowledge Stack diagram in the project brief: each layer is
built on, and blocked by, the one below it.
