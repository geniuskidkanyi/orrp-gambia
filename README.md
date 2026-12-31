# Open Router & Access Point Registry Protocol (ORRP)

**A federated, peer-to-peer hardware provenance, SSID binding, and anti-theft specification for hotspot billing platforms in The Gambia.**

* **Status:** Draft Proposal (`v1.0-plan`)
* **Primary Specification:** [`rfcs/0001-open-router-registry-protocol.md`](rfcs/0001-open-router-registry-protocol.md)
* **Working Group:** Gam Hotspot Association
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
├── README.md                                  # Project overview and working group guide
├── CONTRIBUTING.md                            # How to propose edits and vote on RFCs
├── rfcs/
│   └── 0001-open-router-registry-protocol.md  # Proposed protocol white paper (RFC-0001)
├── schema/
│   └── orrp-v1.openapi.yaml                   # REST and webhook contract (draft)
└── test-vectors/
    └── fingerprints.json                      # Canonical SHA-256 and Ed25519 test vectors
```

---

## How Platforms Integrate (Two Tiers)

1. **Tier 1: REST and Webhook Bridge (Fastest Start):**
   * Platforms keep their existing stack (PHP/Laravel, Node.js, Python, Ruby) and call signed HTTPS endpoints (`check_and_claim` and `events`) using their `Ed25519` keypair, receiving real-time `COLLISION_ALERT` webhooks.
2. **Tier 2: Federated P2P Node (`libp2p`):**
   * Platforms wanting zero dependency on external servers run a containerized `orrp-node` sidecar replicating the signed event log over Kademlia DHT and GossipSub into local PostgreSQL or SQLite storage.

---

## How to Participate in the Working Group

Under the **Gam Hotspot Association**, this specification is currently in draft review with no locked reference implementation yet. Before freezing `v1.0`, participating Gambian billing teams should review **RFC-0001** and vote on five open governance and technical questions (Section 7 of the RFC):

1. **Admission Threshold:** DNS TXT verification plus endorsement from 2 peers or 3?
2. **Legacy Fleet Grace Window:** How many days should newly admitted platforms have to batch-import existing routers and APs?
3. **Dispute Resolution SLA:** Response window (`48h` vs `72h`) when two platforms hit `DISPUTED_REVIEW` on overlapping hardware.
4. **Telemetry Retention TTL:** Automatic purge window for restricted audit logs (raw WAN IP and timestamps).
5. **Initial Vendor Test Matrix:** Priority router and AP models for our shared test-vector suite.

### Ways to Contribute
* **Comment:** Open a GitHub Issue or Discussion referencing the RFC section number.
* **Propose Changes:** Fork the repo, edit [`rfcs/0001-open-router-registry-protocol.md`](rfcs/0001-open-router-registry-protocol.md), and open a Pull Request.
* **Join the Roll Call:** Add your platform name and technical contact under **Working Group Participants** below via PR.

---

## Working Group Participants

| Platform | Domain | Status |
| :--- | :--- | :--- |
| **Gam Hotspot Association** | `association.gm` | Working Group Convenor |
| *Your Platform Here* | *`yourdomain.gm`* | *Open PR to join* |
