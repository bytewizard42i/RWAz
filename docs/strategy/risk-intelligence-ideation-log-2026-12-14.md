# Multi-industry risk intelligence — ideation decision log
**Date:** 2026-12-14. **Status:** concepts for evaluation, not implemented, legally cleared or commercially validated.

## Executive direction
Establish a standalone, independent risk intelligence/data-engine product, integrated by APIs with CryptoSure (insurance), 4DeFi (qualified risk transfer) and RWAz/DIDz/Midnight (verifiable asset attributes). The engine should support crypto first, then property, automotive, equipment and additional asset classes without duplicating shared infrastructure. A separate repository is desired but **has not yet been created**.

## Product architecture
1. **Data layer:** historically comprehensive *aspiration* for source-backed loss events, exposures, provenance, revisions, evidence independence, deduplication, permissioned claims and privacy-safe market observations. Historical coverage is necessarily incomplete; missing denominators cannot be treated as zero risk.
2. **Intelligence layer:** separate evidence credibility, completeness, relevance, recency and uncertainty; versioned domain-specific frequency/severity models, confidence ranges, backtesting, stress testing, risk-factor APIs, independent model validation.
3. **Transaction layer:** 4DeFi integration for legally permitted risk-transfer diligence and transactions, with confidential positions segregated from data products. RiskAtlas must not exploit client-specific confidential information against customers.

## New differentiators proposed in discussion
- **Risk Transparency Score** alongside estimated risk: measures evidence sufficiency, provenance and uncertainty, not the underlying probability of loss. Low transparency must not automatically be mislabeled as high risk.
- **Universal Risk Passport:** portable, time-stamped, issuer-signed risk attributes for wallets, real property, vehicles, equipment; issuer authority, expiry, revocation, evidence links and scoped disclosure. Token ownership alone does not establish legal title or factual truth.
- **Cross-industry dependency and correlation graph:** identify common cloud vendors, custody providers, infrastructure, geographic catastrophe exposure and operational dependencies; distinguish proven dependencies from speculative correlations and avoid false diversification.
- **Scenario/stress-test simulator:** model hypothetical breaches, outages, catastrophes and correlated losses, with ranges, assumptions and sensitivity analyses rather than spurious precise point forecasts.
- **Evidence marketplace:** authorized auditors, inspectors and security firms provide signed attestations; require verification, conflict-of-interest safeguards, quality controls and anti-pay-to-play governance.
- **RWA lifecycle updates:** incorporate authorized inspections, accidents, maintenance, transfers and changing hazards, with immutable chronology and periodic re-verification.
- **Broader institutional customers:** insurers, reinsurers, lenders, investors, fleet operators, property managers and other risk teams; potential API, subscription, analytics, alerts, due diligence and custom research revenues.
- **Network effects:** verified historical losses + permissioned claims + permitted aggregate marketplace outcomes improve risk models, which can support more customers and feedback; no claim that this is automatic or unbiased.

## Brand and repository decision
**RiskAtlas** (platform) and **LossLedger** (underlying crypto loss registry) are *working labels only*. A prior quick trademark check in conversation indicated potentially serious RiskAtlas conflict in insurance analytics; **do not treat that preliminary finding as legal clearance or a final trademark opinion**. Before public naming, obtain authoritative USPTO and relevant jurisdiction trademark review, service overlap analysis, domain/handle review and legal advice. Evaluate alternate distinctive names. The user wants a standalone **private** repository for the engine, not embedded in 4DeFi; repository creation is pending tooling/access.

## Action plan
1. Select and clear distinctive name; establish separate private repository.
2. Consolidate existing registry and modular-core specs as initial architecture docs.
3. Define canonical incident/asset/exposure schemas, provenance and source licensing.
4. Build crypto data ingestion and evidence-review MVP with reproducible analytics and denominator coverage.
5. Design privacy and licensing boundaries for CryptoSure and 4DeFi integrations.
6. Prototype risk transparency, passports, dependency graph and stress testing.
7. Pilot a second domain (real estate **or** automotive) to demonstrate core reuse, keeping domain actuarial models separate.
8. Commission independent actuarial, regulatory and security reviews before production.

## Links to companion decisions
- `docs/strategy/crypto-loss-intelligence-registry.md`
- `docs/strategy/riskatlas-multi-industry-core-engine.md`

**Decision:** Preserve all concepts for subsequent prioritization. Do not represent ideas as existing products, regulatory approval, validated actuarial results or completed repository creation.
