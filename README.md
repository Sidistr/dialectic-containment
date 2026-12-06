# Dialectic Containment

**A Downgrade-Resilient Post-Quantum Containment Stack over ML-KEM and ML-DSA**  
*Position Paper v5 — Open Design Draft for Community Review*

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24904256.svg)](https://doi.org/10.5281/zenodo.24904256)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

## Overview

**Dialectic Containment** does not propose a new cryptographic primitive. Instead, it defines a layered migration and containment architecture built over standardized post-quantum primitives—**ML-KEM** (FIPS 203), **ML-DSA** (FIPS 204), hybrid TLS 1.3 key exchange (**RFC 9846**, **RFC 9954**, **RFC 10024** `X25519MLKEM768`), and external PSK mixing (**RFC 9258**, **RFC 9973**, **RFC 8784**).

While TLS 1.3 protects individual handshake transcripts against in-flight stripping, multi-node distributed clusters (institutional HSM/MPC vaults, BFT/Raft control planes, high-availability clusters, and DVT operator transports) remain exposed to **cross-session downgrade vectors** during multi-year PQC transitions—including middlebox-induced fallback-on-failure, node configuration drift, and backward-compatible hybrid-to-classical fallback behavior.

## Architecture Summary

* **Layer 1 — Cluster-Wide Monotonic Anchor (`Profile A`):** Acts as an algorithm-layer, cluster-coordinated counterpart to HSTS (RFC 6797), addressing cross-session gaps left by stateless signals such as `TLS_FALLBACK_SCSV` (RFC 7507, obsoleted by RFC 8996).
* **Partial-Order Tier Model:** Security tiers are defined as mandatory mechanism sets $\tau = (S_{\text{KEM}}, S_{\text{SIG}})$ ordered by component-wise superset inclusion ($\succeq / \supseteq$), using a dual-signature transition tier (`{Ed25519, ML-DSA-65}`) to preserve strict monotonicity.
* **Staged Commit & Separate Thresholds:** Separates governance threshold signatures ($t_{\text{gov}}$) from readiness receipts ($q_{\text{ready}} \ge n - f$) collected via replay-protected shadow handshakes before locking a new minimum tier into $R_t$.
* **Deadlock-Free Freshness (`ARCANUM-HEARTBEAT`):** Uses committee-signed heartbeats combining strictly increasing sequence numbers (`hb_seq`) with local monotonic elapsed-time tracking to mitigate both `max_anchor_age` cluster deadlocks and local clock-rollback attacks.
* **Explicit Trade-Offs (*Schranken*):** Candidly documents operational limits, including Out-of-Band Re-Genesis for post-commit recovery or algorithm sunsetting, `max_anchor_age` exposure windows, and governance blocking coalitions ($\ge n - t_{\text{gov}} + 1$).
* **Optional `Profile B` Addendum (Air-Locked Compute / zkML):** Separates unidirectional data-diode transport (pre-established keys and symmetric ratcheting) from interactive Layer 0/1 handshakes, paired with keyed-MAC AONT-RS dispersal and prover containment.

## Paper

* **PDF (v5):** [`pqc_dialectical_containment_stack.pdf`](./pqc_dialectical_containment_stack.pdf)
* **Zenodo Archive:** [https://doi.org/10.5281/zenodo.24904256](https://doi.org/10.5281/zenodo.24904256)

## Status & Open Questions for Review

This document is an **open conceptual design draft** intended to gather prior-art pointers and critique from protocol engineers and cryptographers (e.g., IETF `PQUIP`, `TLS WG`, NIST `pqc-forum`). It does **not** claim mechanized formal verification or propose a finished standard.

Feedback is especially welcome on three open questions:
1. Is there existing prior art for a persistent, cluster-coordinated minimum-tier anchor at the PQC negotiation layer?
2. Is component-wise superset ordering ($\tau = (S_{\text{KEM}}, S_{\text{SIG}})$ with dual-signature transition) operationally viable, or is an explicit `supersedes` transition preferable?
3. Are `hb_seq` + local monotonic elapsed-time heartbeats practical for enforcing `max_anchor_age` freshness across long-lived BFT/MPC clusters?

## Citation

```bibtex
@misc{atakan2026dialectic,
  author       = {Atakan, Mert},
  title        = {Dialectic Containment: A Downgrade-Resilient Post-Quantum Containment Stack over ML-KEM and ML-DSA (Position Paper v5)},
  year         = {2026},
  month        = dec,
  publisher    = {Zenodo},
  version      = {v5},
  doi          = {10.5281/zenodo.24904256},
  url          = {[https://doi.org/10.5281/zenodo.24904256](https://doi.org/10.5281/zenodo.24904256)}
}
```

## License & Contact

* **Documentation & Paper:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
* **Contact:** `mert@arcanumlayer.com`
