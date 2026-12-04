---
name: bugcrowd_report_template
description: Use when writing, rewriting, auditing, or packaging a Bugcrowd submission. Provides a VRT-first report spine, P1-P5 severity and override rules, evidence and reproduction discipline, humanization and AI-triage resistance, OOS and duplicate rebuttals, submission-field mapping, and a lint script. Triggers include Bugcrowd report, VRT, P1-P5, severity override, out-of-scope response, duplicate report, submission draft, report rewrite, report audit.
---

# Bugcrowd Report Template

A reporting protocol for Bugcrowd submissions. The report is written for two readers: the program triager who decides validity and priority, and the VRT/automation layer that classifies it before a human sees it. The structure is stable; the VRT category and P-level are argued, not guessed.

This skill is portable. It contains no personal paths, no engagement-specific identifiers, and no dependency beyond Python 3 for the linter.

## When to load

- Drafting a new Bugcrowd submission.
- Rewriting a report that reads generically or buries the verdict.
- Mapping a finding to the Vulnerability Rating Taxonomy (VRT).
- Choosing or defending a P1–P5 priority, especially when overriding the VRT default.
- Responding to an out-of-scope, informational, or duplicate closure.
- Auditing a report before submission.
- Packaging reproduction so a triager can run it from the zip alone.

For HackerOne submissions, use `hackerone_report_template`. The evidence discipline is shared; the platform fields and VRT logic are not.

## Bugcrowd vs other platforms

| Dimension | Bugcrowd |
|---|---|
| Classification | VRT category and subcategory; the category carries a default priority |
| Severity | P1–P5 (Critical, High, Medium, Low, Informational; confirm the program's labels) |
| Form fields | Title, Target, VRT, Severity, Description, Steps to Reproduce, Expected Result, Actual Result, Impact, Remediation, References, Attachments |
| Triage risk | Wrong VRT, wrong target, OOS, duplicate, "informational" downgrade |
| Key lever | A severity rationale that names the VRT default and justifies any override |

## The ten non-negotiables

1. **One report, one root cause.** Two mechanisms means two reports.
2. **Choose the VRT deliberately.** Exact category first; closest parent only with an explanation.
3. **The title is the argument.** Root cause, target, impact, worst case.
4. **The first 200 words carry the verdict.** Summary and severity rationale before mechanics.
5. **Label every claim.** Executed, inferred, derived, or hypothetical.
6. **Impact is numeric and actor-specific.** Who loses what, how much, how often, under which precondition.
7. **Reproduction runs from the package alone.** No missing file, no author-machine path.
8. **Every reproduction step says what it proves.** Observation, relevance, consequence.
9. **Severity has two layers.** The VRT default and your P-level, with a written rationale if they differ.
10. **Pre-empt OOS and duplicates.** Name the nearest sibling and the clause a triager might apply.

## Workflow

| Phase | Produce | Exit condition |
|---|---|---|
| **0. Claim contract** | One sentence: *because X is missing at Y, actor Z can cause W*. VRT candidate. P-level hypothesis. Target and scope check. | Claim fits one sentence and one root cause |
| **1. Evidence plan** | Claim → subclaim → evidence → procedure table. Proof level per subclaim. | Every claim has an artifact or is labeled inferred |
| **2. Draft** | Quick or full report from the spine. | Every required section present |
| **3. Falsify** | Defender pass, cold-reader pass, duplicate/OOS pass. | Surviving objections recorded |
| **4. Package** | Self-contained steps, pinned versions, markers, hashes, attachments. | Clean-sandbox run passes |
| **5. Lint and hand off** | `scripts/check_report.py` clean. Manual gates. | No errors; warnings explained |

The agent stops at **ready for operator review**. Filing and external communication belong to the operator.

## Choose the tier

| Tier | Use when | Sections |
|---|---|---|
| **Quick** | P4/P5, clear mechanism, no contested VRT | Title, metadata, summary, target, steps, expected/actual, impact, remediation |
| **Full** | P1–P3, **or** severity override, OOS risk, duplicate risk, multi-component chain | All sections in `templates/full-report.md` |

When in doubt, write the full tier.

## The spine

| # | Section | Bugcrowd field |
|---|---|---|
| 1 | **Title** | Title |
| 2 | **Metadata** | Target, VRT, Severity, CVSS, Asset, Version |
| 3 | **Summary** | Three parts: C-level 2 to 3 lines, technical paragraph, bullet chain |
| 4 | **Severity rationale** | Description / Severity justification |
| 5 | **Target and affected surface** | Target / Description |
| 6 | **Actor model** | Description |
| 7 | **Expected vs actual** | Expected Result / Actual Result |
| 8 | **Root cause** | Description |
| 9 | **Steps to reproduce** | Steps to Reproduce |
| 10 | **Impact** | C-level loss, technical mechanism, then per-consequence subheads or numbers |
| 11 | **What is not claimed / OOS** | Description |
| 12 | **Duplicate differentiation** | Description |
| 13 | **Remediation** | Remediation |
| 14 | **References and evidence** | References / Attachments |

Use `#` for top-level sections, `##` for subsections, `###` for numbered steps. Put `---` before every top-level section after the title. Never start a heading with a digit.

## Summary and Impact structure

Apply this operator instruction verbatim to both sections. Fill it from the finding; keep the shape fixed.

```text
SUMMARY IS TOO SHORT AND ALSO CONTAIN LARGE PARAGRPAHS TEXT WHICH IS VERY GENERIC AND ALSO VISUALLY DIFFICULT TO NAVIGATE. MAKE IT MORE CONTENTFULL WITH FOLLOWNG THE TANSITION ROOT CAUSE LEADS TO IMPACT THAT LEADS TO CONSEQUENCES ETC.... (THIS SHOULD ACT AS: FIRST PARAGRAPH OF 2/3 LINES AS A PLAIN EXPLAINATION OF WHOLE ISSUE AND IMPACT IN C-LEVE LANGUAGE, THEN SECOND PARGRAPH A TECHNICAL ONE, THEN MAYBE THIRD ONE OR MAYBE BULLETS/NUMBERS ETC). SAME WITH IMPACT SECTION, MAKE IT FIRST EXPLAIN THE IMPACT IN SIMILAR TRANSITION (PLAIN C-LEVEL IMPACT IN ONE PARRAPH OF 3/4 LINES, THEN TECHNICAL PARGRAPH AND THEN SUBHEADINGS OR MAYBE BULLETS/NUMBERS ETC). THESE BOTH SECTIONS, SUMMARY AND IMPACT, ARE THE BACKBONE OUR REPORT WHICH DECIDES IF WE ARE WINING BOUNTY OR NOT, SO MAKE THEM THE STRONGEST ONES.

ALL THROUGH THE REPORT USE HUMANIZED WORDING/PHRASES/SENTENCES. NO EMOJIS, NO EM-DASHES AND NO SYMBOLS.
```

The Summary and Impact are the backbone of the report. Do not write them as one large paragraph.

**Summary**

1. **C-level paragraph, 2 to 3 lines.** Plain language: what is broken, who is affected, what they lose, and the worst case. No file names, no function names, no CWE. A non-technical reader should understand the business risk.
2. **Technical paragraph, 4 to 6 sentences.** The exact control that is missing, where it is missing, what the code does instead, and what you executed. Use the system's nouns and one or two numbers.
3. **Navigation block.** A short bullet or numbered chain: root cause, impact, consequence, worst case. Then one sentence for the fix.

**Impact**

1. **C-level paragraph, 3 to 4 lines.** Who loses what, how much, and the worst case, in plain language. No code names.
2. **Technical paragraph.** The mechanism and the precondition. What state is reachable, why the control fails, what you executed, and the numbers that make it real.
3. **Consequences.** Subheadings or a numbered list, one consequence each, with actor, amount, repeatability, and precondition.

Rules: verdict in the first sentence of the Summary; no paragraph longer than 6 sentences; no em dashes, arrows, emoji, section signs, or decorative symbols.

Detail: `references/summary-impact.md`.

## VRT selection

1. Open the program's VRT dropdown or the public VRT.
2. Search for the exact subcategory that names the missing control.
3. If no exact match exists, choose the closest parent and explain the mapping in one sentence.
4. Record the VRT default priority. If your P-level differs, write a severity rationale.
5. Do not invent a category. Do not choose a broader category to inflate priority.

Full taxonomy guidance: `references/vrt-and-severity.md`.

## Severity and P-level

Bugcrowd uses P1–P5. Confirm the program's labels; some use "P1–P4" or different names.

| Level | Typical label | Typical scope |
|---|---|---|
| P1 | Critical | Broad compromise, high-value asset, low prerequisite |
| P2 | High | Significant impact with a realistic prerequisite |
| P3 | Medium | Bounded impact, compensating controls |
| P4 | Low | Limited security consequence |
| P5 | Informational | Best-practice or no demonstrated impact |

Every full report includes:

- the VRT category and its default priority;
- your P-level and CVSS 3.1 vector;
- a severity rationale if the two differ, or if the finding is borderline;
- a conditional matrix: assumption → P-level if true → P-level if false.

Do not inflate to reach a reward band. Do not accept the VRT default if the demonstrated impact is higher; write the override.

## Evidence contract

| Level | Meaning |
|---|---|
| 0 | Theoretical |
| 1 | Source-supported |
| 2 | Environment-confirmed |
| 3 | Controlled reproduction |
| 4 | End-to-end demonstrated |
| 5 | Independently cross-checked |

Every claim carries a level. Reproduction includes pinned versions, deterministic inputs, expected output, a negative control, and a clean-sandbox run from the delivered package. See `references/evidence-and-repro.md`.

## Voice

Engineer-to-engineer. Short sentences, active voice, concrete nouns, numbers. First person for executed work. One idea per paragraph. No emoji, no exclamation marks, no rhetorical questions, no em dashes, no arrows, no section signs, no decorative symbols. Build an **anchor lexicon** of four to eight specific nouns per finding and use them naturally.

Avoid the generic vocabulary in `references/voice-and-ai-triage.md`.

## Duplicate and OOS

Run three passes before packaging:

1. **Defender:** hidden authorization, upstream validation, compensating control, policy exclusion, environment difference.
2. **Cold reader:** in scope, evidenced, overstated, coherent, triageable. Name the weakest sentence.
3. **Duplicate/OOS:** compare root cause, transition, prerequisite, asset, and fix against the nearest sibling; pre-empt the OOS clause a triager might apply.

Common OOS clauses and rebuttal patterns: `references/duplicate-and-oos.md`.

## Packaging

```
REPORT.md
README.md
poc/                  # scripts and sources used by the steps
logs/                 # raw outputs
evidence/             # artifacts cited outside the steps
screenshots/          # rendered excerpts, with input text
attachments/          # HAR, video, zip if needed
SHA256SUMS.txt
```

The **Steps to Reproduce** section must not reference `evidence/`, `logs/`, `poc/`, `screenshots/`, or `repro/`; it embeds or writes what it needs. Other sections may reference artifacts freely. A triager may never open the zip, so the report alone must be convincing.

## Lint

```bash
python3 scripts/check_report.py REPORT.md --package .
python3 scripts/check_report.py REPORT.md --package . --tier quick
```

It checks title length, heading hierarchy, separators, fences, unresolved paths, step self-containment, `Proves:` length, VRT and P-level presence, CVSS score consistency, severity-rationale presence, banned vocabulary, placeholders, internal IDs, table integrity, summary length, weak impact language, and sentence/paragraph caps.

## Bugcrowd fields

| Field | Source |
|---|---|
| Title | Report title, same string |
| Target | Exact in-scope target identifier |
| VRT | Category / subcategory |
| Severity | P1–P5, matching the rationale |
| CVSS | Full vector, if the form asks |
| Description | Summary + body |
| Steps to Reproduce | Numbered steps |
| Expected Result | Expected section |
| Actual Result | Actual section |
| Impact | Impact section |
| Remediation | Recommended fix |
| References | Evidence index / links |
| Attachments | Package zip, HAR, screenshots, video |

Full mapping and checklist: `references/submission-fields.md`.

## Files

```
SKILL.md
README.md
LICENSE
install.sh
references/spine.md
references/vrt-and-severity.md
references/evidence-and-repro.md
references/voice-and-ai-triage.md
references/duplicate-and-oos.md
references/submission-fields.md
references/vuln-classes.md
templates/full-report.md
templates/quick-report.md
templates/metadata-block.md
examples/worked-p2.md
scripts/check_report.py
```

## Handoff

The report is ready when:

- the claim fits one sentence;
- the VRT category is exact or the fallback is explained;
- the P-level matches the demonstrated impact, with a rationale if it differs from the VRT default;
- every claim has a level and an artifact;
- the package reproduces in a clean sandbox;
- the nearest duplicate and the likely OOS clause are addressed;
- **What is not claimed** is honest;
- the linter passes.

Then stop. The operator files.
