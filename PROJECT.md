# Spot Bidding Module

## What This Is

A modular spot bidding application that enables shippers to run spot freight auctions with curated carrier pools and intelligent bid evaluation. Works as a standalone application or plugs into existing TMS systems. Part of a larger TMS modular app store offering where shippers can pick and install the modules they need.

## Core Value

Enable shippers to efficiently procure spot freight through intelligent carrier bidding — curated carrier pools, multi-dimensional evaluation, and flexible award workflows that go beyond lowest-price selection.

## Requirements

### Validated

(None yet — ship to validate)

### Active

**Load Qualification & Eligibility (Pre-Bid Gate)**
- [ ] System determines if load should go to spot bidding
- [ ] Check contract coverage, rate benchmarks, capacity status
- [ ] Handle urgency, shipment value, risk profile, regulatory constraints
- [ ] Route ineligible loads to fallback logic

**Bid Strategy Selection**
- [ ] Support multiple auction types (open bid, sealed bid, reverse auction, target-price)
- [ ] Configurable duration (flash 5-15 min, standard 30-90 min)
- [ ] Multiple award rules (lowest price, lowest total landed cost, weighted score)
- [ ] Auto-retry and parallel micro-auction capabilities

**Carrier Pool Construction**
- [ ] Filter carriers by lane history, equipment, scorecard, compliance
- [ ] Support rate sanity bounds (anti-gaming)
- [ ] Generate curated invite list (10-50 carriers, not 1000)
- [ ] Shipper manages their own carrier relationships

**Bid Package Creation**
- [ ] Include load details, time windows, equipment requirements
- [ ] Support optional/hidden target prices
- [ ] Define penalties, accessorial rules, SLA expectations
- [ ] Show historical benchmarks and suggested rate bands

**Bid Launch & Distribution**
- [ ] Distribute via carrier portal, email deep-links, API
- [ ] Track invite timestamps and read receipts
- [ ] Send auto-reminders
- [ ] Capture carrier decline reasons

**Real-Time Bid Collection & Validation**
- [ ] Validate bids against price floor/ceiling, equipment, feasibility
- [ ] Compliance and duplicate detection
- [ ] Real-time bid ranking
- [ ] Flag suspicious bids and unreliable carriers

**Bid Evaluation Engine**
- [ ] Score on price, on-time performance, cancellation history, claim ratio
- [ ] Factor carrier tier, carbon footprint, exception frequency
- [ ] Produce best bid, recommended bid, and risk-adjusted ranking

**Award Decision**
- [ ] Manual mode: planner selects winner
- [ ] Assisted mode: system recommends, planner approves
- [ ] Accept winning bid, auto-reject others
- [ ] Trigger backup if winner declines

**Tendering & Carrier Confirmation**
- [ ] Send award notification
- [ ] Require digital acceptance with SLA lock-in
- [ ] Auto-timeout non-responses
- [ ] Fallback to next-best bid, re-auction, or broker escalation

**Execution Hand-off**
- [ ] Convert bid to shipment
- [ ] Push to execution module or external TMS
- [ ] Share pickup details
- [ ] Activate track & trace integration points

**Post-Execution Settlement & Audit**
- [ ] Capture final freight cost and accessorials
- [ ] Track rate deviations and invoice vs bid mismatch
- [ ] Auto-match bid to invoice
- [ ] Flag overbilling with exception workflow

**Platform Capabilities**
- [ ] Standalone mode (shipper has no TMS)
- [ ] TMS integration mode (plugs into existing systems)
- [ ] Load ingestion via manual upload
- [ ] Load ingestion via ERP/WMS/Data lake integration

### Out of Scope

- Learning Loop & Model Improvement — deferred to v2+; data collection hooks included in v1 architecture
- Autonomous award mode — deferred to v2+; architecture designed to accommodate
- 3rd party carrier portal integration — optional add-on, not required for v1
- Mobile app — web-first, mobile later
- Real-time carrier GPS tracking — hand off to execution/tracking module

## Context

This is the first module being built for a TMS modular app store. The app store concept allows shippers of any size to pick modules they need — spot bidding is one of many planned modules.

The spot bidding module must work in two deployment scenarios:
1. **Standalone**: Shipper has no TMS, uses this module directly with manual load upload or ERP integration
2. **Integrated**: Shipper has existing TMS, module plugs in via API

Carrier relationships are shipper-owned. Each shipper brings their own carrier network. Future versions may optionally integrate with 3rd party carrier marketplaces.

The architecture must be future-proof for:
- Autonomous award mode (system awards under guardrails without human approval)
- Learning Loop (ML-driven carrier selection, dynamic pricing, auction optimization)
- Additional distribution channels (mobile app, SMS)
- 3rd party carrier portal integrations

## Constraints

- **Tech Stack**: Node.js (backend), Next.js (frontend), Supabase (database + auth), Vercel (deployment)
- **Modularity**: Must be self-contained with clear API boundaries for TMS integration
- **Multi-tenant**: Support multiple shippers with isolated data
- **Extensibility**: Plugin architecture for future auction types, scoring dimensions, and integrations

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Node.js + Next.js + Supabase + Vercel stack | Fast iteration, serverless scale, modern tooling | — Pending |
| Manual + Assisted award modes in v1 | Ship core value first, add automation later | — Pending |
| Shipper-owned carrier model | Shippers have existing relationships; avoid cold-start problem | — Pending |
| Curated carrier pools (10-50) over broadcast | Differentiator from commodity TMS; better bid quality | — Pending |
| Data hooks for Learning Loop in v1 | Collect data now, enable ML features later without migration | — Pending |

---
*Last updated: 2026-01-28 after initialization*
