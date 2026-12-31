# RFC-0001: Open Router & Access Point Registry Protocol (ORRP)
**A Proposed Federated Peer-to-Peer Hardware Provenance, SSID Binding, and Anti-Theft Architecture for Gambian Hotspot Networks**

* **Status:** Draft Proposal (Request for Comments)
* **Version:** 0.1-draft
* **Target Region:** The Gambia (Extensible to West Africa)
* **Working Group:** Gambian Hotspot Billing Developers Consortium (Open Invitation)

---

## Abstract

Commercial Wi-Fi hotspot operators across **The Gambia** (from urban corridors in Serrekunda, Banjul, Bakau, Brusubi, and Kololi to regional hubs in Brikama, Farafenni, Soma, and Basse) rely on distributed networks of gateway routers (MikroTik RouterBOARD, pfSense) paired with dozens of indoor and roof-mounted access points (TP-Link, Ubiquiti, MikroTik, Ruijie). As operators adopt cloud billing platforms, hardware theft, unauthorized relocation, and rogue SSID hijacking have become shared operational risks across the industry.

Currently, a stolen roof-mast access point or gateway router can be factory-reset and onboarded onto another billing platform within minutes because platforms share no hardware provenance layer. At the same time, competing platforms understandably avoid single-vendor "central databases" due to commercial competition, customer privacy concerns, and single-point-of-failure risks.

This RFC proposes the **Open Router & Access Point Registry Protocol (ORRP)**, a neutral, federated peer-to-peer (P2P) registry designed collaboratively for Gambian multi-vendor hotspot networks. ORRP binds hardware identifiers for **both gateway routers and downstream access points** to designated SSIDs using salted SHA-256 hashes and Ed25519 signed claims. If adopted by the working group, it will enable automated onboarding checks, theft and relocation alerts, MAC-cloning mitigations, sanitized attribution workflows, and cryptographic ownership transfers without exposing customer PII or giving any single company control over the network.

---

## 1. Problem Statement & Threat Model

### 1.1 Gambian Deployment Realities
In a typical Gambian hotspot deployment, one central gateway router (commonly behind Starlink, Gamtel G-Fiber, or Africell/QCell/Comium 4G/5G CGNAT) feeds **5 to 30+ downstream access points** across compounds, markets, and shopfronts.

* **Access Points Are Exposed Targets:** Roof-mast CPEs and shop-front APs (`TL-WR840N`, `CPE210`, `UniFi AC Mesh`, `Ruijie RG-EW`, `MikroTik Groove/SXT`) sit outside locked enclosures and typically face higher theft and unauthorized relocation rates than core routers.
* **Cross-Network Absorption:** A thief can wipe a router or plug a stolen AP into a competing operator's switch, where standard discovery (`DHCP`, `ARP`, `MNDP`, `LLDP`) can absorb it unless the billing platform checks its fingerprint against a shared registry.
* **MAC Spoofing & Cloning Risk:** Interface MAC addresses on RouterOS, OpenWrt, and some consumer APs can be edited or cloned. ORRP treats MAC cloning as an expected failure mode rather than assuming a single MAC is a cryptographic root of trust.
* **The Centralization Deadlock:** No billing platform should have to upload its fleet roster, subscriber data, or revenue metrics to a competitor's database.

### 1.2 Proposed Design Invariants
1. **Equal Federated Peers:** Every participating platform operates as an equal cryptographic node with no central gatekeeper.
2. **Zero Merchant or Customer PII:** Owner names, phone numbers, GMD balances, raw WAN IPs, and street addresses never enter the public gossip layer.
3. **Dual-Asset Coverage (`ROUTER` + `ACCESS_POINT`):** Protects primary NAS/gateway routers and downstream APs discovered behind them.
4. **Zero-Touch Enforcement:** Discovery, registration, SSID-drift checks, and quarantine run automatically during onboarding and periodic topology scans.
5. **Frictionless Transfers:** Legitimate resale or platform switches clear hardware locks via signed `TRANSFER` events.

---

## 2. Node Identity & Hardware Fingerprinting

### 2.1 Node Discovery (`/.well-known/orrp-node.json`)
Each participating platform generates an **Ed25519** signing keypair and publishes its discovery metadata over HTTPS:

```json
{
  "protocol": "orrp/0.1-draft",
  "region": "GM",
  "platform_id": "example-platform.gm",
  "public_key": "ed25519:9f82c1a4...",
  "key_fingerprint": "sha256:4b71e90d...",
  "gossip_multiaddr": "/dns4/p2p.example-platform.gm/tcp/4001/p2p/12D3KooW...",
  "webhook_url": "[https://api.example-platform.gm/api/v1/p2p/registry/webhook](https://api.example-platform.gm/api/v1/p2p/registry/webhook)",
  "key_valid_from": "2027-01-01T00:00:00Z"
}
