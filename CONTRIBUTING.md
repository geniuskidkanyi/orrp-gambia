# Contributing to the Open Router & Access Point Registry Protocol (ORRP)

Thank you for collaborating on **ORRP**, an open, vendor-neutral standard protecting hotspot routers and access points across The Gambia and West Africa. Because participating platforms are independent businesses, this repository follows a transparent Request for Comments (RFC) process so every member has an equal voice.

---

## 1. How to Join the Working Group

Any hotspot billing platform, WISP operator, or network engineer building tools for the ecosystem is welcome to participate:

1. **Fork this repository** on GitHub.
2. **Add your platform** to the **Working Group Participants** table in [`README.md`](README.md) with your platform name, primary domain, and current status (`Reviewing RFC`, `Sandbox Testing`, or `Live Node`).
3. **Open a Pull Request** titled `chore: add <Platform Name> to working group`.

---

## 2. Proposing Changes to the Specification (RFC Process)

All protocol changes happen through Pull Requests against `rfcs/` so every discussion is documented in public:

1. **Small Clarifications & Typos:** Open a Pull Request directly against [`rfcs/0001-open-router-registry-protocol.md`](rfcs/0001-open-router-registry-protocol.md).
2. **Substantive Protocol Changes:**
   * Open a **GitHub Issue** first using the `[RFC Proposal]` prefix to outline the problem, proposed change, and security or privacy impact.
   * Reference that issue in your Pull Request so working group members can review the reasoning alongside the diff.
3. **Major New Capabilities (Post-v1.0):** Copy `rfcs/0001-open-router-registry-protocol.md` to a new numbered file (`rfcs/0002-<short-title>.md`) and submit it as a `Draft Proposal`.

---

## 3. Voting & Consensus Rules

To keep the protocol neutral and prevent any single vendor from dominating decisions:

* **Review Window:** Substantive RFC Pull Requests remain open for at least **72 hours** (3 days) so all participating platforms have time to review.
* **Quorum & Approval:** A proposal moves from `Draft` to `Accepted` once at least **two-thirds (2/3)** of active working group platforms approve the Pull Request (`LGTM` / GitHub PR Approval) with no unresolved blocking security objections.
* **Security & Privacy Veto:** Any change that exposes raw merchant PII, unhashed MACs/serials, or raw customer WAN IPs in the public gossip payload is automatically rejected.

---

## 4. Submitting Code, SDKs & Test Vectors

When contributing OpenAPI definitions, reference scripts, or test vectors:

* **Deterministic Hashing:** Verify that your `DeviceHash` and `BindingHash` outputs match [`test-vectors/fingerprints.json`](test-vectors/fingerprints.json) byte-for-byte before opening a PR.
* **Zero Proprietary Lock-In:** Reference code and SDK examples (PHP/Laravel, Node.js, Python, Ruby, RouterOS scripts) must use standard open libraries (`Ed25519`, `SHA-256`) and never hardcode a single platform's domain as mandatory.
* **No Real Customer Data:** Never commit live router serial numbers, real customer MAC addresses, private signing keys, or production webhook URLs into test fixtures.

---

## 5. Reporting Security Vulnerabilities

If you discover a flaw in the fingerprinting scheme, signature verification, or replay protection that could allow hardware spoofing or false theft locks:

* **Do not open a public GitHub Issue** with exploit details.
* Contact the working group maintainers privately first so a coordinated patch and key-rotation advisory can be issued to all participating platforms.

---

## 6. Code of Conduct

* Critique technical designs, never competing businesses.
* Respect commercial boundaries: platforms collaborate on hardware anti-theft provenance while competing freely on pricing, UX, and customer service.
