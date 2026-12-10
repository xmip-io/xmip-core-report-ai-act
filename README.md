# xmip-core-report-ai-act

AI Act, as the Regulation Quest probes it (ADR-0072, amendment 2026-12-08).
Regulation (EU) 2024/1689, as amended by the Digital Omnibus on AI,
Regulation (EU) 2026/1744: a deployer's duties, an installation using an AI
system under its authority. Xmip itself is no AI system. Moved here whole
from `xmip-core-report` on 2026-12-09, its tests with it.

| Item | What it is |
| --- | --- |
| `AiAct` | The `report::Regulation`, offered on every surface as `AI Act`, its requirements in order |
| `Reached` | The AI systems the flows reach: a gap behind every Location, the deployer's inventory saying which (open problem 451) |
| `Literacy` | AI literacy: a gap closed outside Xmip |
| `Oversight` | Human oversight: assigned outside Xmip, and a paused Subscription holding a flow's Messages for a person to review |
| `Monitoring` | Monitoring the AI system: the deployer's |
| `Logs` | Logs kept at least six months: a gap behind `[audit] storage` |
| `Disclosure` | Disclosing generated content: a gap behind each Send Location (open problem 451) |
| `tests.rs` | Every state of every probe, and every word the regulation says held to ADR-0072 clause 8 (`report::fixture::held_to_its_words`) |

Each requirement, its citation and what its probe finds is tabled once, in
ADR-0072's amendment of 2026-12-08; the text read, and when, is in
`src/lib.rs`. A finding is evidence, a gap or not applicable, never a
verdict: whether an installation meets the regulation is its owner's legal
judgment.

`xmip-core-operate` composes it among the regulations every surface offers,
the Regulation Report's choices (`reports::regulations()`); nothing else
names it.

`architecture.toml` carries the maturity.

## Verification

The included workflow is manual-only and calls the versioned shared workflow at
`xmip-io/.github@v1`.
