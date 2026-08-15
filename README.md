# Qi Sun

I build governance and evaluation systems for AI-assisted work where a human
still has to sign off. The common pattern is simple: define what an agent may
do, preserve the evidence behind its output, test the exact result against
pre-agreed rules, surface what remains unresolved, and keep final acceptance
with an accountable person.

The open-source work below turns that pattern into one method layer and four
applied projects across software delivery, product risk, model risk, control
assurance, and tokenized-finance research.

## Selected work

| Project | What it does |
|---|---|
| [Governance-Driven Agentic Coding](https://github.com/QiSun2026/governance-driven-agentic-coding) | The method layer underneath the projects below. It defines agent authority, budgets, stop conditions, candidate binding, evaluation rules, and deterministic validation for software work that still requires human acceptance. |
| [Product Risk Review](https://github.com/QiSun2026/product-risk-review-skill) | Checks whether claims about complex investment products have correctly scoped evidence before they enter accountable human review. |
| [Model Risk Review](https://github.com/QiSun2026/riskfirewall-model-risk-review) | Turns synthetic model-development evidence into a traceable review package and blocks progression when material evidence or challenge results remain unresolved. |
| [Risk Control Assurance](https://github.com/QiSun2026/crypto-audit-analytics-monitor-demo) | Uses deterministic tests and synthetic cases to check the integrity of evidence packs for transactions, processes, and AI actions. |
| [TradFi-onchain Decision Workbench](https://github.com/QiSun2026/tradfi-onchain-decision-workbench) | Routes public-source diligence across tokenized traditional-finance candidates and preserves unsupported claims as explicit research stops. |

The repositories use Python, YAML and JSON Schema, pytest, and static bilingual
reports. Their public evidence comes from synthetic or public-information cases;
human authorization remains outside the software.
