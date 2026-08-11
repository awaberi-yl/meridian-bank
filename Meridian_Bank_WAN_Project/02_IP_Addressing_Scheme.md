# IP Addressing Scheme — VLSM (Variable Length Subnet Masking)

**Base network:** `172.16.0.0/16` (private, RFC 1918)
**Design goal:** waste zero usable addresses, size every subnet to the actual user
count plus realistic growth room, and keep every WAN link a clean `/30`.

## Step 1 — Rank requirements largest to smallest

| Site | Users | Host bits needed | Block chosen |
|---|---|---|---|
| HQ | 500 | needs 3× VLAN /24s | `/22` (1,024 addresses) |
| Douala (A) | 120 | up to 254 | `/24` (254 usable) |
| Buea (B) | 60 | up to 126 | `/25` (126 usable) |
| Garoua (C) | 30 | up to 62 | `/26` (62 usable) |
| Maroua (D) | 15 | up to 30 | `/27` (30 usable) |
| WAN links (×4) | 2 each | 2 | `/30` (2 usable) each |

## Step 2 — Allocation table

| Site | Network | Mask | CIDR | Usable Range | Broadcast |
|---|---|---|---|---|---|
| **HQ** | 172.16.0.0 | 255.255.252.0 | /22 | 172.16.0.1 – 172.16.3.254 | 172.16.3.255 |
| **Douala (A)** | 172.16.4.0 | 255.255.255.0 | /24 | 172.16.4.1 – 172.16.4.254 | 172.16.4.255 |
| **Buea (B)** | 172.16.5.0 | 255.255.255.128 | /25 | 172.16.5.1 – 172.16.5.126 | 172.16.5.127 |
| **Garoua (C)** | 172.16.5.128 | 255.255.255.192 | /26 | 172.16.5.129 – 172.16.5.190 | 172.16.5.191 |
| **Maroua (D)** | 172.16.5.192 | 255.255.255.224 | /27 | 172.16.5.193 – 172.16.5.222 | 172.16.5.223 |
| WAN: HQ–Douala | 172.16.5.224 | 255.255.255.252 | /30 | .225 (HQ) – .226 (Douala) | 172.16.5.227 |
| WAN: HQ–Buea | 172.16.5.228 | 255.255.255.252 | /30 | .229 (HQ) – .230 (Buea) | 172.16.5.231 |
| WAN: HQ–Garoua | 172.16.5.232 | 255.255.255.252 | /30 | .233 (HQ) – .234 (Garoua) | 172.16.5.235 |
| WAN: HQ–Maroua | 172.16.5.236 | 255.255.255.252 | /30 | .237 (HQ) – .238 (Maroua) | 172.16.5.239 |

Everything fits inside `172.16.0.0/21` (172.16.0.0 – 172.16.7.255) — a single
contiguous, summarisable block. HQ can advertise this whole block as one OSPF/BGP
summary route toward any future ISP/CamTel edge, instead of 9 separate routes.

## Step 3 — Per-site VLAN sub-allocation (see `03_VLAN_Design.md` for rationale)

### HQ — 172.16.0.0/22 split into three /24s (one /24 held in reserve for growth)
| VLAN | Purpose | Subnet | Gateway |
|---|---|---|---|
| 10 | Core Banking Servers | 172.16.0.0/24 | 172.16.0.1 |
| 20 | Staff / Users | 172.16.1.0/24 | 172.16.1.1 |
| 30 | Management / NOC | 172.16.2.0/24 | 172.16.2.1 |
| — | Reserved for growth | 172.16.3.0/24 | — |

### Douala — 172.16.4.0/24 split /25 + /26 (+ /26 reserved)
| VLAN | Purpose | Subnet | Gateway |
|---|---|---|---|
| 20 | Staff | 172.16.4.0/25 | 172.16.4.1 |
| 30 | Management | 172.16.4.128/26 | 172.16.4.129 |
| — | Reserved | 172.16.4.192/26 | — |

### Buea — 172.16.5.0/25 split /26 + /27 (+ /27 reserved)
| VLAN | Purpose | Subnet | Gateway |
|---|---|---|---|
| 20 | Staff | 172.16.5.0/26 | 172.16.5.1 |
| 30 | Management | 172.16.5.64/27 | 172.16.5.65 |
| — | Reserved | 172.16.5.96/27 | — |

### Garoua — 172.16.5.128/26 split /27 + /28 (+ /28 reserved)
| VLAN | Purpose | Subnet | Gateway |
|---|---|---|---|
| 20 | Staff | 172.16.5.128/27 | 172.16.5.129 |
| 30 | Management | 172.16.5.160/28 | 172.16.5.161 |
| — | Reserved | 172.16.5.176/28 | — |

### Maroua — 172.16.5.192/27 split /28 + /29 (+ /29 reserved)
| VLAN | Purpose | Subnet | Gateway |
|---|---|---|---|
| 20 | Staff | 172.16.5.192/28 | 172.16.5.193 |
| 30 | Management | 172.16.5.208/29 | 172.16.5.209 |
| — | Reserved | 172.16.5.216/29 | — |

## Why this is "zero waste"

Each block is the *smallest power-of-two block that still fits the user count*.
No branch was given more address space than its own headroom justifies, and the
one deliberately reserved sub-block per site is explicit growth capacity, not waste
— it is called out and sized to roughly double the branch, matching the bank's
stated trajectory of "rapidly growing."
