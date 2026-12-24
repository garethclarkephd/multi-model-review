# multi-model-review

Controlled research into using more than one language-model family to review, critique, and adversarially test code diffs, research reasoning, specifications, and technical prose.

![Visual abstract](docs/figures/visual-abstract.svg)

**[Open interactive visual abstract →](https://garethclarkephd.github.io/garethclarkephd/visuals/multi-model-review/interactive.html)**

## Background

Early multi-agent debate papers suggested that having language models critique one another improves reasoning and factuality ([Du et al., 2023](https://arxiv.org/abs/2305.14325); [Liang et al., 2023](https://arxiv.org/abs/2305.19118)). Follow-up evaluations narrowed that picture considerably: LLMs struggle to self-correct reasoning reliably without external feedback ([Huang et al., 2023](https://arxiv.org/abs/2310.01798); [Kamoi et al., 2024](https://arxiv.org/abs/2406.01297)), recognise and favour their own generations when acting as judges ([Panickssery et al., 2024](https://arxiv.org/abs/2404.13076)), and perform better when diverse model juries replace a single judge ([Verga et al., 2024](https://arxiv.org/abs/2404.18796)).

Meanwhile, homogeneous multi-agent debate rarely beats self-consistency or voting at matched compute ([Zhang et al., 2025](https://arxiv.org/abs/2502.08788); [Choi et al., 2025](https://arxiv.org/abs/2508.17536)), and free-form debate can lose accuracy over rounds when sycophancy or persuasive errors flip a stronger model ([Wynn et al., 2025](https://arxiv.org/abs/2509.05396); [Yao et al., 2025](https://arxiv.org/abs/2509.23055)). Two 2026 studies examine cross-model review directly, finding partially disjoint fault discovery confounded by reviewer capability ([Song, 2026](https://arxiv.org/abs/2610.01471)) and directional asymmetry in code review ([Xiang et al., 2026](https://arxiv.org/abs/2607.21656)).

## Motivation

Practitioners often switch model families mid-session and catch bugs or overstated claims the authoring model missed. Yet anecdotal wins do not establish whether cross-model critique beats a fresh-context pass by the same model, which protocol maximises true catches per token, or how to prevent a persuasive critic from introducing new errors ("false flips"). This repository evaluates review workflows under matched, blinded controls instead of debate intuition.

## Reframed Bet & Kill Bar

Following Phase 1 ([docs/DECISIONS.md](docs/DECISIONS.md)), the study tests **uncorrelated fault discovery paired with evidence-gated verification**, not free-form multi-round debate:

- **Core bet:** A second model family run in a blind, clean context acts as an independent counterexample generator whose critique raises verifiable defect recall—*provided* findings are accepted only when backed by an exact `file:line` contradiction, reproducible counterexample, or runnable check.
- **Explicit kill bar:** Drop cross-model review for any task category where it fails to beat fresh-context same-model self-review on verifiable defect detection or produces more false flips than true catches.

## Falsification Strategy

Four controls guard against common evaluation traps:

1. **Directionality control:** Balance artefacts authored by each model family (or run both review directions on a paired subset) to separate cross-family diversity from raw reviewer capability ([Song, 2026](https://arxiv.org/abs/2610.01471); [Xiang et al., 2026](https://arxiv.org/abs/2607.21656)).
2. **Clean negative controls (25%):** Six of 24 corpus artefacts are audited to zero known defects so false-alarm rates and unnecessary edits are measured directly.
3. **Selection-bias control & blind scoring:** Ground-truth defects come from human-caught bugs, failing tests, or independently planted faults—never defects found solely by one evaluated model. Scoring stays blind to which protocol produced each critique.
4. **Matched acceptance step & blind-eval staging:** All four protocols pass through the same three-way triage (`Accept / Reject / Uncertain`), so one-shot critics and multi-turn threads face identical false-flip scoring. A deterministic `PreToolUse` `blind_guard` hook prevents answer leakage during evaluation runs.

## Methodology

- **Phase 1 (Literature & tooling sweep):** Source ratings (`Strong`, `Moderate`, `Anecdotal`) separating same-model from cross-model evidence in [docs/FINDINGS.md](docs/FINDINGS.md) and [docs/SOURCES.md](docs/SOURCES.md).
- **Phase 2 (24-artefact ground-truthed corpus):** Three categories—research reasoning/specs, code diffs, and technical prose—plus 6 clean negative controls. Every critique uses a verbatim-quote + `file:line` evidence gate.
- **Phase 3 (Four-protocol ablation):**
  - **Protocol A:** Deterministic checks + fresh-context same-model self-review (baseline).
  - **Protocol B:** One-shot clean-context cross-model critique.
  - **Protocol C:** Blind parallel critique + defect-level Jaccard agreement + single reconciliation pass.
  - **Protocol D:** Capped sequential peer thread (2–4 alternating turns with an explicit `AGREED / CONTESTED / RESOLVED / ESCALATED` status table).

## Current Status

- **Phase 1 — complete:** Twelve arXiv-verified papers logged and graded (see [docs/FINDINGS.md](docs/FINDINGS.md)). Self-preference, sycophancy, and compute-matched parity with voting strongly disfavour ungrounded multi-round debate and motivate the evidence-gated design above.
- **Phase 2–3 — infrastructure ready, no comparison scores yet:** The blind corpus builder (`scripts/build_corpus.py`), clean negative-control audit, blind staging script, and deterministic `blind_guard` hook are built and tested. **No Phase 3 protocol-vs-protocol metrics are published yet.**

## Next Steps

- Execute the Phase 3 pilot starting with research reasoning/specs, then expand to code diffs and technical prose.
- Publish aggregate Phase 3 recall, false-alarm, false-flip, Jaccard overlap, and token-cost tables in `docs/FINDINGS.md` without exposing private corpus files.
- Test whether a deterministic pre-check between Turn 1 and Turn 2 reduces sycophantic flips in sequential threads (Protocol D).
- Validate against open-source PR review benchmarks such as [`code-review-benchmark`](https://github.com/withmartian/code-review-benchmark) alongside the local 24-artefact corpus.

## Reproducibility and Local Boundaries

The literature survey, bibliography, methodology decisions, and corpus-builder script live here. Materialised evaluation bundles (`corpus/`) stay local and gitignored because they sample artefacts from separate repositories on disk.

## Repository Layout

- [AGENTS.md](AGENTS.md) — Operating rules, citation requirements, and evidence-strength definitions.
- [docs/FINDINGS.md](docs/FINDINGS.md) — Sourced findings organised by the five research questions.
- [docs/SOURCES.md](docs/SOURCES.md) — Verified bibliography of papers, write-ups, and tools.
- [docs/DECISIONS.md](docs/DECISIONS.md) — Scope, methodology, kill bar, and Phase 2–3 experimental controls.
- `docs/figures/` — Static visual abstract (`visual-abstract.svg`).
- [scripts/build_corpus.py](scripts/build_corpus.py) — Deterministic builder for the blinded corpus, scoring rubric, and anti-leakage checks.

## References

All 12 arXiv citations verified 24 Dec 2026 via `export.arxiv.org`: [Du2023](https://arxiv.org/abs/2305.14325), [Liang2023](https://arxiv.org/abs/2305.19118), [Huang2024](https://arxiv.org/abs/2310.01798), [Panickssery2024](https://arxiv.org/abs/2404.13076), [Verga2024](https://arxiv.org/abs/2404.18796), [Kamoi2024](https://arxiv.org/abs/2406.01297), [Zhang2025](https://arxiv.org/abs/2502.08788), [Choi2025](https://arxiv.org/abs/2508.17536), [Wynn2025](https://arxiv.org/abs/2509.05396), [Yao2025](https://arxiv.org/abs/2509.23055), [Xiang2026](https://arxiv.org/abs/2607.21656), [Song2026](https://arxiv.org/abs/2610.01471).

Tooling references verified HTTP 200 on 24 Dec 2026: [Aider Architect/Editor](https://aider.chat/2024/09/26/architect.html), [llm-council](https://github.com/karpathy/llm-council), [pal-mcp-server](https://github.com/BeehiveInnovations/pal-mcp-server), [code-review-benchmark](https://github.com/withmartian/code-review-benchmark), and [pr-agent](https://github.com/qodo-ai/pr-agent).

## Licence

- **Code and scripts** (`scripts/`): [MIT License](LICENSE).
- **Documentation and findings** (`README.md`, `docs/`, `AGENTS.md`): [CC BY 4.0](LICENSE-DOCS).
