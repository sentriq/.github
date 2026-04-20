# Sentriq

**SaaS platform for alarm monitoring and operational security.**

Sentriq ingests events from physical security devices, classifies them with a hybrid edge + cloud AI pipeline, and dispatches them to human operators with full context for triage — turning alarm floods into actionable signals.

---

## Ecosystem

| Component | Stack | Role | Status |
|---|---|---|---|
| **[bifrost](https://github.com/sentriq/bifrost)** | Rust | Edge agent — receives alarm events (SIA DC-09, SurGard), edge AI classification, streams to cloud via WebSocket TLS | Fase 1–2 ✓ |
| **[cloud-gateway](https://github.com/sentriq/cloud-gateway)** | TypeScript · Node · pnpm | Cloud backend — event ingestion, re-scoring, persistence, dispatch to operators. Contains sub-services: bifrost-gateway, auth-service, warm-path-worker, operator-api, cloud-ai-engine, cloud-gather, cloud-scoring, feature-builder | Fase 1–2 ✓ · Fase 3 in design |
| **[tower](https://github.com/sentriq/tower)** | React (planned) | Operator UI — real-time event view, triage, classification | Fase 2+ |
| **[source](https://github.com/sentriq/source)** | TBD | Admin & supervisor API — annotation store, supervisor labels, provisioning | Fase 4 |
| **[dealer](https://github.com/sentriq/dealer)** | TBD | Wholesale & white-label layer — multi-tenant delegation, ownership transfer | Fase 4+ |
| **[matrix](https://github.com/sentriq/matrix)** | TBD | Agentic orchestration — consumes scoring alerts, dispatches to keyholders | Fase 5 |
| **[design](https://github.com/sentriq/design)** | Markdown | Cross-cutting docs — Ecosistema v1 masters, RFCs, architecture decisions | Living |

---

## Architecture principles

- **Hot path / warm path separation.** Real-time operator dispatch via Redis Pub/Sub (<50 ms). Persistence and analytics via Redis Streams + BigQuery (warm).
- **Edge-first AI with cloud augmentation.** The Bifrost classifies at the edge with low latency; Cloud AI Engine re-scores asynchronously using global context (account history, zone baselines, cross-account correlation).
- **Wire format as contract.** All cross-module communication goes through versioned, Zod-validated schemas. See [cloud-gateway/docs/architecture-conventions-v1.md](https://github.com/sentriq/cloud-gateway/blob/main/docs/architecture-conventions-v1.md).
- **Synapse module taxonomy.** Canonical naming defined in [design](https://github.com/sentriq/design).

---

## Contributing

Sentriq is currently under active development. Public contribution guidelines will be published with the first public release.

For questions or commercial inquiries: `rhpsystems@gmail.com`
