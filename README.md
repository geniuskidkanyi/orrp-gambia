# Open Router & Access Point Registry Protocol (ORRP)

**A federated, peer-to-peer hardware provenance, SSID binding, and anti-theft specification for hotspot billing platforms in The Gambia.**

* **Status:** Draft Proposal (`v0.1-draft`)
* **Primary Specification:** [`rfcs/0001-open-router-registry-protocol.md`](rfcs/0001-open-router-registry-protocol.md)
* **License:** Apache 2.0 / CC-BY-4.0 (Open Consortium Standard)

---

## Why This Exists

Across The Gambia, hotspot operators deploy gateway routers alongside dozens of roof-mounted and shop-front access points (`MikroTik`, `TP-Link`, `Ubiquiti`, `Ruijie`). Today, stolen or relocated hardware can be factory-reset and onboarded onto another billing platform within minutes because platforms share no hardware provenance layer.

At the same time, no billing platform should have to surrender its fleet roster, subscriber data, or revenue metrics to a competitor's central database.

**ORRP solves this without a central gatekeeper:**
* **Equal Federated Peers:** Every participating platform runs an equal node signed with its own `Ed25519` keypair.
* **Zero Customer PII:** Owner names, phone numbers, GMD balances, raw WAN IPs, and street addresses never enter the shared registry.
* **Routers + Access Points:** Covers both primary gateway routers (`ROUTER`) and downstream access points (`ACCESS_POINT`).
* **Automated Protection:** Automatically flags unexpected SSID/site changes, quarantines stolen hardware across participating platforms, and enables 1-click cryptographic ownership transfers when hardware is legitimately resold.

---

## Repository Structure

```text
orrp-spec/
├── README.md                                  # Project overview & working group guide
├── CONTRIBUTING.md                            # How to propose edits & vote on RFCs
├── rfcs/
│   └── 0001-open-router-registry-protocol.md  # Proposed protocol white paper (RFC-0001)
├── schema/
│   └── orrp-v1.openapi.yaml                   # REST & webhook contract (in progress)
└── test-vectors/
    └── fingerprints.json                      # Canonical SHA-256 & Ed25519 test vectors
