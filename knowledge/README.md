# Wylth Knowledge Base

Canonical, source-aware knowledge about Wylth, its products, customers, industry, brand, and competitors. This directory is the source of truth for Wylth-related knowledge used in research, strategy, brainstorming, and content creation.

## Purpose

Help an AI research and content partner understand Wylth accurately, distinguish evidence from assumption, and avoid inventing company facts. It was initialized from the root `aios-intake.md` (Wylth Company Intake, date checked 8 December 2026).

## Structure and canonical files

| Category | Canonical file | Contains |
|---|---|---|
| Company | `company/overview.md` | Identity, legal entity, business model, purpose, geography |
| Products | `products/platform-and-modules.md` | Four core systems, ten modules, capabilities, intended users |
| Audience | `audience/mfds-and-ifas.md` | MFD/IFA definitions, workflows, challenges, goals, content implications |
| Industry | `industry/indian-mutual-fund-distribution.md` | Terminology, ecosystem, statistics, regulation, trends |
| Brand | `brand/positioning-and-voice.md` | Positioning, promise, taglines, tone, content direction, prohibited claims |
| Competitors | `competitors/competitive-landscape.md` | Named competitors, alternatives, differentiation, comparison limits |
| Research | `research/sources-and-open-questions.md` | Source inventory, open questions, confirmation needs, gaps |

Each category has one canonical file. Do not duplicate the same facts across files; link to the canonical file instead.

## Evidence labels

Every important claim should carry one of these labels:

- **[Verified]** — Independently verified against an authoritative source (for example AMFI/SEBI for industry facts).
- **[Wylth-published]** — Published by Wylth on its own official channels. Not independently tested.
- **[Third-party]** — Claimed by a secondary or external source, not the subject company.
- **[Interpretation]** — Analysis, framing, brand personality, tone, or content guidance derived from the available sources. Not a published claim or established fact.
- **[Hypothesis]** — A working assumption about audience, market, or industry behaviour. Not measured or independently established.
- **[Unverified]** — Needs confirmation; do not present as fact.
- **Source-qualified labels** — Labels that name a source and say "via intake" (for example `[AMFI-sourced via intake]` or `[SEBI/AMFI context via intake]`) mean the information comes from that source as recorded in the intake but has not been independently re-checked.
- **Compound or qualified labels** — Where a label combines categories with `/` or adds a qualifier (for example `[Third-party / provider-published]` or `[Unverified — channel strategy]`), each part has the meaning above.

**Note:** Most content was derived from the intake document. Items tagged "via intake" have not been independently re-checked against the live source; confirm before external use. A `[Verified]` label requires an actual independent check.

## Source and date conventions

- Record the source URL and the date checked next to the information it supports.
- Preserve the reporting period of every statistic. Never present a historical figure as current.
- Keep original source dates; do not fabricate access or verification dates.
- If sources conflict, record the discrepancy and flag it rather than choosing silently.
- Time-sensitive information (statistics, regulation, product availability) must be re-checked before external use.

## Maintenance

Normal knowledge updates follow the root `CLAUDE.md` / `AGENTS.md` operating manuals. When new verified information appears, update the relevant canonical file with its source and date. Do not rerun `/onboard` for ordinary updates, and preserve existing knowledge when merging.
