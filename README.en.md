# Quality AI Writing

> A pre-sign review standard, three-line audit workflow, and de-identified case library for high-stakes knowledge-work documents.

In investment memos, policy/industry research, project proposals, implementation guides, and decision briefs, the most damaging failures are rarely surface-level “AI prose.” They are **conflated definitions, unsupported extrapolations, cross-document number mismatches, and unclear decisions**. This repository packages a maintainable standard, concise methodology notes, fictional/de-identified before-and-after cases, and vendor-neutral Agent Skills.

For project status, scope, feedback, and public-material boundaries, see [`STATUS.md`](STATUS.md).

---

## 30-second example: what “de-AI-ing” misses

| AI Draft (smooth prose, no typos) | After Three-Line & Boundary Review |
| --- | --- |
| “The company holds RMB 120M in orders inside a 28% CAGR sector. Earnings should grow 25%+ annually for three years; recommend immediate IC approval.” | **Hold pending verification.** Splits RMB 38M binding contracts from RMB 82M non-binding letters of intent; surfaces 64% single-customer concentration and RMB 45M planned CapEx; blocks jumping from sector CAGR to single-company profit forecasts. |

See the full fictional case: [`2026-12-20-investment-dd-veto`](cases/2026-12-20-investment-dd-veto.md).

---

## High-stakes workflow guide

| Document type | Start here | Primary risk caught |
| --- | --- | --- |
| **Investment / Commercial DD** | [`claim-evidence-boundary.md`](notes/claim-evidence-boundary.md) · [`three-line-audit`](skills/three-line-audit/) | Binding vs. non-binding metrics, omitted counter-evidence, ungrounded forecasts |
| **Policy & Industry Research** | [`document-roles-and-scope.md`](notes/document-roles-and-scope.md) · [`evidence-ladder.md`](notes/evidence-ladder.md) | Pilot-to-industry extrapolation, valid-but-inapplicable sources |
| **Multi-File Proposals & Guides** | [`three-line-review.md`](notes/three-line-review.md) · [`three-line-audit`](skills/three-line-audit/) | Summary vs. table budget mismatches, document-role drift, partial edits |
| **Executive / Public Briefs** | [`two-layer-writing.md`](notes/two-layer-writing.md) · [`pre-sign-review`](skills/pre-sign-review/) | Dense jargon burying the decision; split into executive layer + technical annex |

## Core design principles

- **Three-line separation:** Fact, reasoning, and prose are reviewed independently. Clean formatting or zero banned-word hits never prove factual accuracy or logical validity.
- **Claim–evidence–boundary matrix:** Key claims pair an evidence tier (L1–L4) with what the evidence proves, what it *cannot* prove, failure conditions, and open checks.
- **Document-role discipline:** Research reports explain mechanisms; guides state requirements; proposals commit scope and budgets—never blur their authority.
- **Two-layer writing & stopping rules:** Pair a crisp decision-ready main text with a verifiable technical annex, and stop revising once new checks no longer change judgment, structure, or action.
- **Role of de-AI-ing:** Remove hollow filler without deleting essential terms, numbers, conditions, or owners.

## Scope & privacy boundaries

Applicable to Chinese and English knowledge-work documents. It **does not** replace primary fact checking, domain review, legal/compliance sign-off, or the author’s responsibility for what they sign.

Identifiable client, employer, or project materials, unpublished drafts, and unredacted working records are strictly excluded. Keep local drafts inside [`inbox/`](inbox/) (gitignored).

## Repository map

| Path | Contents |
|---|---|
| [`STANDARD.md`](STANDARD.md) | Complete pre-sign standard (risk tiers, veto scan, 8 dimensions, high-stakes gates, stop rules) |
| [`principles/`](principles/) | Eight review dimensions: definitions, diagnostic questions, common failures, repairs |
| [`notes/`](notes/) | 18 concise methodology notes (incl. three-line review, claim-evidence-boundary, document roles, two-layer writing) |
| [`cases/`](cases/) | 15 fictional or de-identified before-and-after revision cases |
| [`traditions/`](traditions/) | 19 traceable Chinese and English source notes |
| [`skills/`](skills/) | 5 vendor-neutral Agent Skills: `pre-sign-review`, `three-line-audit`, `ai-prose-detect`, `mock-reader`, `case-intake` |
| [`scripts/`](scripts/) | Case schema validation, dimension coverage, and advisory prose-signal scans |

## Using & validating locally

Copy any directory under `skills/` into your Agent's skills directory (Cursor, Codex, Antigravity, etc.), then run:

```bash
python -m unittest discover -s tests -v
python scripts/check_cases.py
python scripts/case_coverage.py
```

## Status

| Item | Current value |
|---|---|
| Version | `1.0.0` |
| Cases | 15 |
| Method notes | 18 |
| Source and writing references | 19 |
| Skills | 5 |
| Last revision | 2026-12-20: Three-line audit, claim–evidence–boundary, document roles, two-layer writing, and 4 fictional cases |

See [`CHANGELOG.md`](CHANGELOG.md) for revisions and [`MAINTENANCE.md`](MAINTENANCE.md) for intake and maintenance rules.

## License

- **Code and scripts:** [MIT License](LICENSE)
- **Standards, principles, cases, notes, and source descriptions:** [CC BY 4.0](LICENSE-CONTENT)

Chinese README: [`README.md`](README.md).
