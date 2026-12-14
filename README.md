## Pierre-Léonard Karin, Staff Infrastructure Engineer

Reliability, observability and disaster recovery for large-scale SaaS platforms.

12 years in production engineering, from low-level C/C++ on payment systems to a global SaaS platform: 6,000+ VMs across 10 datacenters, production on-call included.

Europe (CET) · EU citizen · Open to international and remote roles

### Impact

Selected outcomes across roles in payment systems, insurance, cloud gaming and enterprise SaaS.

| Area | Outcome |
|---|---|
| Disaster recovery | RPO/RTO reduced from 24 h / 4 h to 2 s / 3 h, with automated database replication and a self-healing standby |
| Backup replication | Inter-site synchronization performance procedures introduced for multi-site backup replication |
| Backup storage | Incremental, deduplicated backups, reducing storage footprint for large customers |
| Platform upgrades | ~40 business-critical global assets upgraded in place, in staged waves with pre/post validation and rollback |
| CI/CD and security | GitOps and GitFlow pipelines introduced, with shift-left security checks (vulnerability, secrets and rootkit scans) |
| Release engineering | Automated package releases with dry-run, rollback, and backport for emergency production releases |
| Alerting | Team-wide alert volume reduced by ~20 % |
| Architecture | 5+ architecture designs adopted |
| Mentoring | 10+ engineers mentored |

### Expertise

Monitoring and alerting · Observability · Incident response and on-call · Disaster recovery and business continuity · Backup and data protection · Infrastructure automation · Fleet lifecycle management · Release and change management · Identity and access · Technical architecture · Hiring · Training and mentoring

Currently building up: cloud-native platforms, AI infrastructure.

### Projects

#### AXGF (Axiom Genealogy Format)

An open, AI-centric genealogy data model, designed as a modern successor to GEDCOM.

GEDCOM, the de facto exchange format since the 1980s, flattens uncertainty, sources and reasoning into loosely structured text. AXGF makes them first-class: every assertion carries its evidence and a confidence level, in a JSON-native model that both humans and AI systems can read, validate and reason over.

| Component | Role |
|---|---|
| [axgf-spec](https://github.com/plkarin/axgf-spec) | The specification: open standard, JSON-native, released under CC0 |
| [axgf-rs](https://crates.io/crates/axgf-rs) | Reference Rust library, published on crates.io: parsing, validation, GEDCOM conversion |
| [axgf-cms](https://github.com/plkarin/axgf-cms) | Reference application: tree browsing with confidence levels, entity editing, GEDCOM import. A single Rust binary using one .axgf file as its database |

#### Other projects

| Repo | What it is |
|---|---|
| [ax-news](https://github.com/plkarin/ax-news) | Self-hosted tech news intelligence portal, aggregating and translating 200+ sources |
| [ax-agentic-fintech](https://github.com/plkarin/ax-agentic-fintech) | Multi-agent research and execution platform for energy futures (natural gas, crude oil) on Interactive Brokers. Each cabinet runs 9 specialized LLM agents (scouts, analysts, direction) around a shared vector memory. An optional supervisor coordinates several cabinets and reallocates capital on measured performance. Research software, paper trading by default, not investment advice. |
| [gitops-agentic-platform](https://github.com/plkarin/gitops-agentic-platform) | GitOps platform for deploying AI coding agents, with immutable audit trails, automated security pipelines and FedRAMP-aligned controls (not certified) |

[LinkedIn](https://www.linkedin.com/in/pierrekarin)
