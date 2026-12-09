---
name: onboard
description: Perform the initial setup of the Wylth Content Intelligence System by converting the completed aios-intake.md into a structured, source-aware company knowledge base. No personal interview.
---

# Wylth Content Intelligence System — Initial Onboarding

## Purpose

Convert the root `aios-intake.md` into the initial Wylth company knowledge base.

This is a company-information ingestion workflow, not a personal onboarding interview.

The system is a research and content partner focused on Wylth, its products, MFD audience, industry, brand, competitors, and content opportunities.

## When to run

Run when:
- The user requests initial setup or onboarding.
- The repository has been cloned and the initial company intake is ready.
- The user explicitly requests a fresh initial knowledge-base setup.

Do not use this skill for ordinary knowledge updates. Follow the root `CLAUDE.md` or `AGENTS.md` instructions to update knowledge during normal work.

Do not conduct a personal interview or ask the user to answer the original seven personal onboarding questions.

## Step 1: Read project instructions and intake

1. Read `CLAUDE.md` and `AGENTS.md`.
2. Read the complete root `aios-intake.md`.
3. Inspect the existing repository structure.
4. Confirm that the intake is the Wylth Company Intake and contains the onboarding instructions.
5. Do not use the bundled personal intake template as a replacement for the completed company intake.

If the root intake is missing, stop and explain the issue. Do not silently substitute a personal questionnaire.

If the intake is incomplete, use available information and mark missing information as unknown. Do not conduct an interview unless the user explicitly requests clarification.

## Step 2: Create the knowledge structure

Create this structure:

knowledge/
  README.md
  company/
    overview.md
  products/
    platform-and-modules.md
  audience/
    mfds-and-ifas.md
  industry/
    indian-mutual-fund-distribution.md
  brand/
    positioning-and-voice.md
  competitors/
    competitive-landscape.md
  research/
    sources-and-open-questions.md

Preserve all unrelated existing folders and files.

Do not delete or rename Nate Herk's existing repository structure.

## Step 3: Populate the knowledge files

Use the intake as the primary input.

### company/overview.md
Include:
- Company identity and legal entity.
- Website and official links.
- What Wylth does.
- Business model and positioning.
- Company purpose, ambitions and stated goals.
- Geographic presence.
- Source references and verification status.

### products/platform-and-modules.md
Include:
- The four core platform systems.
- All ten named modules.
- Published features and capabilities.
- Integrations and workflows described in the intake.
- Intended users.
- Product claims requiring internal confirmation.
- Source references.

Never present a published claim as independently tested functionality.

### audience/mfds-and-ifas.md
Include:
- Definitions of MFDs and IFAs.
- Primary and adjacent audiences.
- ARN and EUIN context.
- Typical distributor workflows.
- Audience goals and challenges.
- Technology habits and content implications.

Clearly distinguish researched facts from inferred pain points and hypotheses.

### industry/indian-mutual-fund-distribution.md
Include:
- Industry terminology and definitions.
- Indian mutual fund distribution ecosystem.
- Industry statistics with their dates and sources.
- Relevant AMFI and SEBI context.
- MFD, RIA and other relevant role distinctions.
- Regulatory and compliance considerations.

Preserve the reporting period of every statistic. Do not present historical figures as current figures.

### brand/positioning-and-voice.md
Include:
- Brand positioning and promise.
- Taglines and messaging pillars.
- Brand personality and inferred tone.
- Content direction and audience messaging.
- Visual identity guidance and official asset sources.
- Prohibited or risky claims.

Clearly label interpretations of brand voice as interpretations, not formal company guidelines.

### competitors/competitive-landscape.md
Include:
- Competitors named in the intake.
- Alternative platforms and distribution infrastructure.
- Reported capabilities and positioning.
- Potential differentiators.
- Sources and limitations of comparisons.

Do not claim that Wylth is better than a competitor without reliable comparative evidence.

Do not describe the shortlist as a definitive market ranking.

### research/sources-and-open-questions.md
Include:
- Source inventory and URLs.
- Source type and date checked.
- Unresolved questions.
- Claims requiring internal confirmation.
- Conflicting information, if any.
- Information gaps and research priorities.

Keep the original source dates. Do not fabricate access dates or verification.

## Step 4: Apply evidence and source standards

For every important claim, distinguish between:

1. Independently verified facts.
2. Claims published by Wylth.
3. Third-party claims.
4. Reasonable interpretations or hypotheses.
5. Unverified information.

Use source URLs and dates wherever available.

Apply these rules:

- Official Wylth sources are preferred for Wylth's own product and company claims.
- AMFI and SEBI are preferred for relevant industry and regulatory information.
- Competitor official sources are preferred for competitor product claims.
- Secondary articles must be identified as secondary sources.
- Do not invent statistics, integrations, product capabilities, customer outcomes, testimonials or promises.
- Preserve disagreements between sources instead of silently choosing one.
- Flag outdated or time-sensitive information for verification.
- Do not imply that a product feature is available to every customer or plan unless the source confirms it.

The intake is a starting knowledge source, not proof that every claim has been independently verified.

## Step 5: Create the knowledge index

Create `knowledge/README.md`.

It must explain:
- The purpose of the knowledge base.
- What each folder contains.
- Which file is the canonical source for each information category.
- How to distinguish verified facts, company-published claims, hypotheses and unverified claims.
- How source references and dates are recorded.
- That normal knowledge updates follow the root operating manuals.

Avoid duplicating the entire contents of the individual knowledge files in the index.

## Step 6: Protect existing information

This is initial onboarding, not permission to erase existing work.

- Never delete unrelated repository files.
- Never overwrite the root operating manuals.
- Never overwrite the original intake.
- If a target knowledge file already exists, read it first.
- Preserve useful existing information and merge carefully.
- Do not silently replace conflicting information.
- If a safe merge is not possible, stop and report the conflict.
- Do not create unnecessary backups of unrelated files.

Do not create personal files such as `context/about-me.md`, `context/priorities.md`, or `references/voice.md` from this company intake.

## Step 7: Completion report

After creating the knowledge base, report:

1. Which knowledge files were created or updated.
2. What information was organized.
3. Important claims still awaiting verification.
4. Open questions requiring internal confirmation.
5. Any missing sources or incomplete sections.
6. Any conflicts or limitations encountered.

Keep the report concise and actionable.

Do not claim that the knowledge base is fully verified merely because onboarding completed.

## Critical rules

1. No personal interview.
2. No personal writing-sample requirement.
3. No personal productivity or weekly-priority closing prompt.
4. No unnecessary additional skills or files.
5. Do not overwrite `CLAUDE.md` or `AGENTS.md`.
6. Do not modify `.env` or request API keys.
7. Do not invent company or product information.
8. Preserve source provenance and uncertainty.
9. Human approval is required before paid or consequential actions.
10. Initial onboarding creates the foundation; ordinary knowledge maintenance follows the root operating manuals.

---

Adapted from Nate Herk's AIS-OS onboarding architecture for the Wylth Content Intelligence System.
