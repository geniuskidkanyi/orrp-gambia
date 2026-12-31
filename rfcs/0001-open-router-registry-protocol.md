# RFC-0001: Open Router & Access Point Registry Protocol (ORRP)
**Collaborative Specification, Execution Plan, and Governance Blueprint for Gambian Hotspot Networks**

* **Status:** Draft Proposal (Request for Comments)
* **Version:** 1.0-plan
* **Target Region:** The Gambia (Extensible to West Africa)
* **Working Group:** Gam Hotspot Association (Open Invitation)

---

## 1. Executive Summary & Ecosystem Goal

Commercial Wi-Fi hotspot operators across **The Gambia** (Serrekunda, Banjul, Bakau, Brusubi, Kololi, Brikama, Farafenni, Soma, and Basse) run distributed gateway routers (MikroTik RouterBOARD, pfSense) alongside roof-mounted and shop-front access points (TP-Link, Ubiquiti, MikroTik, Ruijie). As operators transition from local Mikhmon tools to cloud billing platforms (such as KonektFi, ChawTech, MikroPay, HotspotGM, and KEBS-TECH), hardware theft, unauthorized relocation, and rogue SSID hijacking threaten operator capital.

A single "central database" controlled by one billing vendor fails in practice: rival providers will not surrender fleet inventories, customer records, or revenue data to a competitor, nor should the industry accept a single point of failure. **ORRP** establishes a neutral, federated peer-to-peer (P2P) registry under the **Gam Hotspot Association** where every participating platform stays independent, zero customer PII is shared, both **routers and access points** are protected, and onboarding checks run automatically.

---

## 2. Core Threat Model & Design Invariants

### 2.1 Gambian Topology Realities
* **Gateway + AP Fan-Out:** One core router (often behind Starlink, Gamtel G-Fiber, or Africell/QCell/Comium 4G/5G CGNAT) typically feeds **5 to 30+ downstream APs**.
* **Higher AP Exposure:** Outdoor CPEs and shop-front APs sit outside locked racks and face higher theft and relocation rates than core gateways.
* **Cross-Platform Absorption:** A factory-reset router or rogue AP plugged into another operator's switch can be auto-discovered via DHCP, ARP, MNDP, or LLDP unless checked against a shared registry.
* **MAC Spoofing & Cloning:** Editable interface MACs on RouterOS, OpenWrt, and budget APs cannot serve as a standalone cryptographic root of trust.

### 2.2 Non-Negotiable Invariants
1. **Equal Federated Peers:** No central gatekeeper or mandatory single-vendor host.
2. **Zero PII in Public Gossip:** Owner names, phone numbers, GMD balances, raw WAN IPs, and street addresses stay inside each platform's private store.
3. **Dual-Asset Coverage:** First-class support for both `ROUTER` and `ACCESS_POINT` records.
4. **Zero-Touch Enforcement:** Automatic fingerprinting, conflict checks, SSID-drift detection, and quarantine during onboarding and topology scans.
5. **Frictionless Transfers:** Signed `TRANSFER` events release hardware for legitimate resale or platform migration.

---

## 3. Node Identity, Hashing & Anti-Cloning Controls

### 3.1 Node Discovery (`/.well-known/orrp-node.json`)
Each participating platform generates an **Ed25519** keypair and serves discovery metadata over HTTPS:

```json
{
  "protocol": "orrp/1.0-plan",
  "region": "GM",
  "platform_id": "example-platform.gm",
  "public_key": "ed25519:9f82c1a4...",
  "key_fingerprint": "sha256:4b71e90d...",
  "gossip_multiaddr": "/dns4/p2p.example-platform.gm/tcp/4001/p2p/12D3KooW...",
  "webhook_url": "[https://api.example-platform.gm/api/v1/p2p/registry/webhook](https://api.example-platform.gm/api/v1/p2p/registry/webhook)",
  "key_valid_from": "2027-01-01T00:00:00Z"
}
```

### 3.2 Deterministic Salted Fingerprints (`ORRP-V1`)
* **Gateway Router (`ROUTER`):**
  `DeviceHash = SHA256("ORRP-V1:RTR:" || Normalize(BoardSerial) || ":" || Normalize(FactoryBaseMAC))`
* **Downstream Access Point (`ACCESS_POINT`):**
  `DeviceHash = SHA256("ORRP-V1:AP:" || Normalize(BurnedInMAC) || ":" || OUI(BurnedInMAC))`
* **SSID & Site Binding:**
  `BindingHash = SHA256("ORRP-V1:BIND:" || DeviceHash || ":" || Trim(BroadcastSSID) || ":" || SiteNonce)`

Normalization rules: uppercase trimmed serials, lowercase colon-delimited burned-in MACs (`orig-mac-address` on MikroTik where available), and trimmed SSIDs.

### 3.3 Mitigating Base-MAC Cloning
* **Multi-Factor Tuple & Consistency Checks:** Pair `BoardSerial` and `FactoryBaseMAC` with interface-set/OUI validation rather than trusting a single editable bridge MAC.
* **Cryptographic Device Identity:** Where supported by hardware or firmware, bind claims to device-held Ed25519 keys or X.509 certificates separate from RADIUS/WireGuard credentials.
* **Trust Tiers:** Attested or WireGuard-enrolled routers carry higher claim weight than passive ARP-discovered APs.
* **Clone Detection & Quarantine:** Simultaneous active claims for the same `DeviceHash` across distinct ASNs, WAN prefixes, or endpoints trigger `POSSIBLE_CLONE` and rate-limited churn throttling, routing contested hardware to `DISPUTED_REVIEW` (requiring proof of purchase) instead of auto-bricking legitimate shops.
* **Honest Threat Boundary:** ORRP deters casual theft and cross-platform re-onboarding of unmodified devices; it cannot cryptographically stop an adversary who clones both MAC and serial onto unattested hardware.

---

## 4. Lifecycle State Machine, Attribution & Wire Contract

### 4.1 State Transitions & Automated Flows
```text
[UNREGISTERED]
      │  Signed REGISTER (ROUTER | ACCESS_POINT)
      ▼
  [ACTIVE] ──── SSID/Parent-Router Mismatch ───► [RELOCATION_ALERT] (Owner Alert)
   │    │    \
   │    │     └─ Simultaneous Multi-Peer Claim ─► [POSSIBLE_CLONE / DISPUTED_REVIEW]
   │    └────── Signed TRANSFER (Resale/Switch) ──► [TRANSFERRED] (Unlocks)
   │
   └─────────── Signed STOLEN ──► [STOLEN / LOCKED] (Quarantines Across Peers)
```

1. **Onboarding Registration:** Gateway onboarding registers the `ROUTER` and scans bridge hosts, DHCP leases, and MNDP/LLDP neighbors to register attached `ACCESS_POINT` records.
2. **SSID Drift & Relocation:** Unauthorized changes to `BindingHash` or parent router emit `RELOCATION_ALERT` and notify the owner (push notification, SMS, or WhatsApp).
3. **Cross-Platform Theft Quarantine:** `check_and_claim` against an `ACTIVE` or `STOLEN` foreign claim returns `409 Conflict`, blocks onboarding or AP pass-through, and emits a `COLLISION_ALERT` webhook to the originating platform.
4. **Legitimate Transfers:** 1-click owner authorization publishes a signed `TRANSFER` event clearing locks across peers.

### 4.2 Tier 1 REST & Webhook Endpoints
* `POST /api/v1/p2p/registry/check_and_claim` (signed with `X-ORRP-Platform`, `X-ORRP-Timestamp`, `X-ORRP-Nonce`, `X-ORRP-Signature`)
* `POST /api/v1/p2p/registry/events` (`REGISTER`, `UPDATE`, `STOLEN`, `TRANSFER`, `LEGACY_REGISTER`)
* `POST <peer.webhook_url>` (`COLLISION_ALERT`, `RELOCATION_ALERT`)

### 4.3 Sanitized Telemetry vs. Restricted Audit Logs
* **Public / Peer Gossip:** `event_id`, `device_hash`, `binding_hash`, `event_type`, `observed_at`, `asn`, `region_hint`, `issuer_platform`, `prev_event_hash`, `signature`.
* **Private Audit Store (TTL-Bound):** Raw WAN IP, handshake/RADIUS timestamp, onboarding account ID, and peer signature kept strictly private for abuse or law-enforcement preservation requests.
* **Tracing Limits:** Offline/wiped hardware cannot be tracked online; Starlink and CGNAT 4G/5G IP geolocation are leads, never proof of address; disputes never authorize vigilante action.

---

## 5. Dual-Tier Federation Architecture

| Tier | Target Teams | Architecture | Integration Effort |
| :--- | :--- | :--- | :--- |
| **Tier 1: REST & Webhook Bridge** | Laravel, Node.js, PHP, Python, Ruby platforms | Signed HTTPS endpoints + `COLLISION_ALERT` webhooks + shared OpenAPI contract | Fast onboarding |
| **Tier 2: Full P2P Node** | High-scale or zero-dependency platforms | Containerized `orrp-node` (`libp2p` Kademlia DHT + GossipSub) into local PostgreSQL/SQLite | Dedicated sidecar rollout |

---

## 6. Phased Consortium Rollout Plan

### Phase 1: Specification Freeze & Working-Group Consensus
* Review and refine `rfcs/0001-open-router-registry-protocol.md`, `schema/orrp-v1.openapi.yaml`, and `test-vectors/fingerprints.json` across **Gam Hotspot Association** members.
* Vote on and lock the five governance parameters in Section 7 before freezing `v1.0`.

### Phase 2: Community SDKs, Test Vectors & Sandbox Testing
* Build shared CI verification scripts and community SDK helpers (PHP/Laravel, Node.js, Python, Ruby) against the canonical test vectors.
* Validate cross-platform signing, conflict responses (`409 Conflict`), and webhook delivery in a shared test environment.

### Phase 3: Gam Hotspot Association Onboarding & Legacy Migration
* Admit participating platforms via DNS TXT verification (`_orrp.<domain>`) and peer endorsement.
* Run a time-boxed `LEGACY_REGISTER` import window; route pre-existing overlaps to `DISPUTED_REVIEW` without interrupting live community Wi-Fi.
* Enforce anti-abuse rules with two-thirds peer consensus key revocation.

### Phase 4: Full `libp2p` Mesh & Regional Expansion
* Deploy containerized `orrp-node` sidecars across participating nodes for decentralized mesh replication.
* Expand vendor test coverage (MikroTik RouterOS 7, TP-Link, Ubiquiti, Ruijie) and extend federation governance across West Africa.

---

## 7. Open Governance Decisions for Gam Hotspot Association Vote

1. **Admission Threshold:** DNS TXT verification plus endorsement from 2 peers or 3?
2. **Legacy Grace Window:** How many days for batch-importing existing routers and APs?
3. **Dispute SLA:** `48h` or `72h` response window for `DISPUTED_REVIEW`?
4. **Audit Retention TTL:** Exact expiration window for restricted raw-IP/onboarding logs.
5. **Initial Vendor Test Matrix:** Priority hardware models and firmware versions for shared CI vectors.
