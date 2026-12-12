---
name: bugcrowd_report_template
description: Use when deriving the Bugcrowd DESCRIPTION paste body from a full/base report. Takes the completed report as input and trims it to the Bugcrowd description field cap (24,100 to 24,500 characters, cap 24,500) using the report-04 spine: Summary, The target, Steps to Reproduce, Impact, Remediation, with an optional Bounty request. Provides VRT and P1-P5 rules, evidence discipline, humanization and AI-triage resistance, and a lint that caps the description and forbids self-killer sections. Triggers include Bugcrowd description, trim report, 24,500 cap, VRT, P1-P5, bounty request, submission draft, report audit.
---

# Bugcrowd Description (from a base report)

This skill turns a finished report into the one file Bugcrowd accepts in the description field. The full report is authored elsewhere, by `report-director`, with no length limit. This skill does not invent findings or author the base. It selects, compresses and orders what is already proven, and it stops at the cap.

Two readers see the description: the program triager who decides validity and priority, and the VRT/automation layer that classifies it before a human looks. The structure is stable; the VRT category and P-level are argued, not guessed.

This skill is portable. It contains no personal paths, no engagement-specific identifiers, and no dependency beyond Python 3 for the linter.

## Input and output

| | File | Owner | Length |
|---|---|---|---|
| In | Base report (`REPORT.md`, `full_report.md`) | `report-director` | No limit |
| Out | Bugcrowd description (`DESCRIPTION.md`, `bugcrowd_description.md`) | this skill | 24,100 to 24,500 characters, cap 24,500 |

Read the base report first. Then derive the description with `templates/trimming-guide.md`. Never cut the Summary verdict, the Impact backbone, the end-to-end proof, or the negative control. The Bounty request is optional: keep it if the base has one and it fits, otherwise omit it. Drop full logs, repeated output, internal IDs, and anything the base already proves twice.

## When to load

- You have a completed base report and need the Bugcrowd description paste.
- The description is over or under the 24,100 to 24,500 target band and needs trimming or restoring.
- The description reads generically or buries the verdict.
- You are mapping a finding to the Vulnerability Rating Taxonomy (VRT).
- You are choosing or defending a P1 to P5 priority, especially over the VRT default.
- You are auditing the description before the operator files it.

For the full report, use `report-director`. For HackerOne, use `hackerone_report_template`. The evidence discipline is shared; the platform fields and the cap are not.

## Bugcrowd vs other platforms

| Dimension | Bugcrowd |
|---|---|
| Classification | VRT category and subcategory; the category carries a default priority |
| Severity | P1 to P5 (Critical, High, Medium, Low, Informational; confirm the program's labels) |
| Form fields | Title, Target, VRT, Severity, Description, Steps to Reproduce, Expected Result, Actual Result, Impact, Remediation, References, Attachments |
| Description cap | 24,500 characters; target 24,100 to 24,500 |
| Triage risk | Wrong VRT, wrong target, OOS, duplicate, "informational" downgrade |
| Key lever | A severity rationale that names the VRT default and justifies any override |

## The ten non-negotiables

1. **One description, one root cause.** Two mechanisms means two reports.
2. **Choose the VRT deliberately.** Exact category first; closest parent only with an explanation.
3. **The title is the argument.** Root cause, target, impact, worst case.
4. **The first 200 words carry the verdict.** Summary and severity before mechanics.
5. **Label every claim.** Executed, inferred, derived, or hypothetical.
6. **Impact is numeric and actor-specific.** Who loses what, how much, how often, under which precondition.
7. **The description stands alone.** A triager may never open the zip.
8. **Every reproduction step says what it proves.** Observation, relevance, consequence.
9. **Severity has two layers.** The VRT default and your P-level, with a written rationale if they differ.
10. **Never hand the triager a rejection.** No "what is not claimed", no duplicate differentiation, no OOS rebuttal in the body. Negative checks live in the engine ledger and the README filing notes.

## Workflow

| Phase | Produce | Exit condition |
|---|---|---|
| **0. Read the base** | The claim in one sentence, the VRT candidate, the P-level, the proven numbers, the negative control. | The base is complete and internally consistent |
| **1. Select** | The sections and paragraphs that must survive the cap. | Summary, Impact backbone and proof chain are marked keep; the optional Bounty request is kept only if it fits |
| **2. Compress** | The description from `templates/bugcrowd-description.md`. | Every kept claim survives with its number and its proof |
| **3. Measure** | Character count and the lint. | 24,100 to 24,500 characters, zero errors |
| **4. Triage pass** | Defender pass, cold-reader pass, ledger check. | Surviving objections recorded in the ledger, not the body |
| **5. Hand off** | `DESCRIPTION.md` for operator review. | No errors; warnings explained |

The agent stops at **ready for operator review**. Filing and external communication belong to the operator.

## The spine

This is the report-04 structure. It is the description body: it starts at `# Summary`. The title, target, VRT and severity are separate Bugcrowd form fields; the severity rationale lives inside Impact.

| # | Section | Bugcrowd field |
|---|---|---|
| 1 | **Summary** (win-first C-level + technical + optional extra + **the attack path / kill chain** + fix suggestions) | Description, first screen |
| 2 | **The Target** (high-level brief + OSINT/recon research paragraph + `## HOW IT WORKS`) | Description |
| 3 | **Steps to Reproduce** (`## Setup`, `## Step 1..N`) | Steps to Reproduce |
| 4 | **Impact** (`## What the attacker gets`, `## What was exposed`, `## What is missing`, `## The worst case`, `## Severity`, `## Detection`) | Impact |
| 5 | **Remediation** | Remediation |
| 6 | **Bounty request** (optional) | Description, closing ask |
| 7 | **Courtesy closing** (1/2 line thank-you + offer, always last) | Description, closing |

Use `#` for top-level sections, `##` for subsections, `###` for inner notes such as `How it works`. Put `---` before every top-level section after the Summary. Never start a heading with a digit.

`## What is missing` lists the absent controls. It is not "what is not claimed". Every bullet names a control the system should enforce and does not.

The spine is a floor, not a cage. Add sections the finding earns, such as a Timeline for a multi-day chain, a Chained impact section when two bugs combine, or a Regulatory section for a data-protection duty. Keep the Summary and Impact backbone first, and put the optional Bounty request last if you use it. Do not add a section to look thorough; add it only when it carries a number, a proof or a consequence the core sections cannot hold.

## Summary and Impact structure

Apply this operator instruction verbatim to both sections. Fill it from the finding; keep the shape fixed.

```text
SUMMARY IS TOO SHORT AND ALSO HAVE LARGE PARAGRPAHS TEXT WHICH IS VERY GENERIC AND ALSO VISUALLY DIFFICULT TO NAVIGATE. MAKE IT MORE CONTENTFULL WITH FOLLOWNG THE TANSITION ROOT CAUSE LEADS TO IMPACT THAT LEADS TO CONSEQUENCES ETC.... (THIS SHOULD ACT AS: FIRST PARAGRAPH OF 2/3 LINES AS A PLAIN EXPLAINATION OF WHOLE ISSUE AND IMPACT IN C-LEVE LANGUAGE, THEN SECOND PARGRAPH A TECHNICAL ONE, THEN MAYBE THIRD ONE OR MAYBE BULLETS/NUMBERS ETC). SAME WITH IMPACT SECTION, MAKE IT FIRST EXPLAIN THE IMPACT IN SIMILAR TRANSITION (PLAIN C-LEVEL IMPACT IN ONE PARRAPH OF 3/4 LINES, THEN TECHNICAL PARGRAPH AND THEN SUBHEADINGS OR MAYBE BULLETS/NUMBERS ETC). THESE BOTH SECTIONS, SUMMARY AND IMPACT, ARE THE BACKBONE OUR REPORT WHICH DECIDES IF WE ARE WINING BOUNTY OR NOT, SO MAKE THEM THE STRONGEST ONES.

ALL THROUGH THE REPORT USE HUMANIZED WORDING/PHRASES/SENTENCES. NO EMOJIS, NO EM-DASHES AND NO SYMBOLS.
```

**Summary**

1. **C-level paragraph, 4 to 5 lines.** For REGULAR readers — plain C-level English brief of the complete vulnerability or chain: what is broken, who is affected, what they lose, the worst case. **Lead with the win** — open with what you proved and the payoff, not caveats. Assertive proof voice ("I proved / the store IS anonymously readable", never "might / could / appears"). **Important sentences bold/italic.** No file names, no function names, no CWE.
2. **Technical paragraph, 4 to 5 lines.** For TECHNICAL readers and triagers — the full mechanism: the exact control missing, where, what the code does instead, what you executed. Bullets/numbers if the situation demands. **Important sentences bold/italic.**
3. **Optional 1 to 2 line extra paragraph** — only if the report is extraordinary, does not fit the two above, and a change is truly necessary. Otherwise omit.
4. **The attack path / the kill chain.** A 2 to 3 line simple plain-language walkthrough, THEN 6 to 7 steps mixing technical and C-level language (what the attacker does + what it achieves). Then 2 to 3 lines of **fix suggestions** in simple + C-level mix. Minor adjustment per situation is OK.

**Impact**

1. **C-level paragraph, 3 to 4 lines.** Who loses what, how much, and the worst case, in plain language. No code names.
2. **Technical paragraph.** The mechanism and the precondition. What state is reachable, why the control fails, what you executed, and the numbers that make it real.
3. **Consequence subsections.** `What the attacker gets`, `What was exposed`, `What is missing`, `The worst case`, `Severity`, `Detection`. One consequence each, with actor, amount, repeatability, and precondition.

Rules: verdict in the first sentence of the Summary; no paragraph longer than 6 sentences; no em dashes, arrows, emoji, section signs, or decorative symbols.

Detail: `references/summary-impact.md`.

## Bounty request (optional)

A reporter **may** end the description with `# Bounty request`. It is optional, not required; a description without it is valid. When present, it converts the proven impact into a concrete, respectful ask. The template gives the pattern as guidance, not an empty slot; write the section in this order:

1. **Restate the proof.** Two sentences: every link was proven end to end, then the scale numbers.
2. **State the band, the bonus and the total.** The P-level band cap, the bonus that matches the blast radius, and the total.
3. **Bullet the case.** Severity (CVSS vector and scope rationale), Sensitivity (records, secrets, cross-tenant data), Proof (N of N live, with the control), Regulation (GDPR or other articles), Standards (OWASP, CWE).
4. **Ask plainly.** One sentence: "I respectfully request a bounty of $<total> for this finding."
5. **Thank the team.** One short closing line and an offer of further evidence.

The amount, the record counts and the CVSS score are finding-specific. The template shows the shape and a worked example; it carries no "[insert bounty]" placeholder. Report 04 used $6,000 total, 27,835 password pairs and CVSS 10.0; use those only to see the shape, never as defaults. If the finding is clear without an ask, omit the section; it is not required.

## VRT selection

1. Open the program's VRT dropdown or the public VRT.
2. Search for the exact subcategory that names the missing control.
3. If no exact match exists, choose the closest parent and explain the mapping in one sentence.
4. Record the VRT default priority. If your P-level differs, write a severity rationale.
5. Do not invent a category. Do not choose a broader category to inflate priority.

Full taxonomy guidance: `references/vrt-and-severity.md`.

## Severity and P-level

Bugcrowd uses P1 to P5. Confirm the program's labels; some use "P1 to P4" or different names.

| Level | Typical label | Typical scope |
|---|---|---|
| P1 | Critical | Broad compromise, high-value asset, low prerequisite |
| P2 | High | Significant impact with a realistic prerequisite |
| P3 | Medium | Bounded impact, compensating controls |
| P4 | Low | Limited security consequence |
| P5 | Informational | Best-practice or no demonstrated impact |

Every description includes:

- the VRT category and its default priority, in the Target or Impact severity subsection;
- your P-level and CVSS 3.1 vector;
- a severity rationale if the two differ, or if the finding is borderline.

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

Every claim carries a level. The description includes the minimal reproduction that proves the claim, a negative control, and the numbers from the base. Full logs and artifacts stay in the base report and the package. See `references/evidence-and-repro.md`.

## Voice — humanize + confident

Engineer-to-engineer, but human. A person talking to the security team, not a form. First person for executed work. Active voice, direct English grammar. Concrete nouns, numbers. One idea per paragraph.

**Confident:**
- Assertive proof voice: "I **proved** / **demonstrated** / **confirmed** / **executed** / **is**" — never "might / could / would / appears to / seems / arguably / possibly".
- **Lead with the win:** the Summary opens with what you proved + the payoff, not caveats.
- Every claim carries a **number or a control**. Severity stated without apology: the CVSS vector + the ONE reason, firm.
- The ask is firm + respectful: "I respectfully request a bounty of $X."
- Frame the negative control as confidence: "the control rules out coincidence."

**Humanize:**
- **Vary sentence rhythm** — mix short punchy sentences with longer ones; uniform cadence reads robotic.
- **Prose for narrative; bullets only for lists/counts/hops.** Bullets everywhere reads robotic.
- Natural connectors ("so", "but", "and"); contractions sparingly.
- Courtesy that is genuine, not groveling.

**Banned — hedge:** `maybe, might, could, would, possibly, seems, should be able to, arguably, somewhat, generally, more or less, more than likely`.
**Banned — AI-cliché:** `delve, leveraging, robust, seamless, comprehensive, crucial, pivotal, "it's worth noting", "in today's landscape", "tapestry", "game-changer", "unlock", "harness", "elevate, furthermore, moreover, in conclusion"`.
Also: no emoji, no exclamation marks, no rhetorical questions, no em dashes, no arrows, no section signs, no decorative symbols. Build an **anchor lexicon** of four to eight specific nouns per finding and use them naturally.

Avoid the generic vocabulary in `references/voice-and-ai-triage.md`.

## Duplicate and OOS

These are **ledger and filing-note** concerns, not report-body sections:

1. **Defender pass.** Hidden authorization, upstream validation, compensating control, policy exclusion, environment difference.
2. **Cold reader.** In scope, evidenced, overstated, coherent, triageable. Name the weakest sentence.
3. **Duplicate/OOS.** Compare root cause, transition, prerequisite, asset, and fix against the nearest sibling.

Record the outcome in the engine ledger and the README filing notes. Do **not** write "what is not claimed", duplicate differentiation, or an OOS rebuttal into the description. If the finding is genuinely weak or duplicate, do not file it. If it is strong, the body argues only strength. See `references/duplicate-and-oos.md`.

## Packaging

The description is delivered with the base package:

```
DESCRIPTION.md          # this skill's output, capped at 24,500
REPORT.md               # report-director's base, unlimited
README.md               # filing notes, including the ledger's negative checks
poc/                    # scripts and sources used by the steps
logs/                   # raw outputs
evidence/               # artifacts cited outside the steps
screenshots/            # rendered excerpts, with input text
attachments/            # HAR, video, zip if needed
SHA256SUMS.txt
```

The **Steps to Reproduce** section must not depend on `evidence/`, `logs/`, `poc/`, `screenshots/`, or `repro/`; it embeds or writes what it needs. Figure embeds (markdown images) are allowed. Other sections may reference artifacts freely. A triager may never open the zip, so the description alone must be convincing.

Screenshots are optional. Add one only when it proves something text cannot: a rendered page, a UI state, or a terminal output that is hard to read as a code block. Capture at the moment of proof, label it with the input that produced it, and redact cookies, tokens and other users' PII. Do not leave an empty figure slot in every step; the base report carries the full screenshot set.

## Lint

```bash
python3 scripts/check_report.py DESCRIPTION.md --package .
```

The lint applies the 24,500 cap to the description file only. A full report named `REPORT.md` or `full_report.md` is not capped. It also checks the report-04 spine (`summary`, `target`, `steps to reproduce`, `impact`, `remediation`; `bounty request` is optional), heading hierarchy, separators, fences, unresolved paths, step self-containment, `Proves:` length, VRT and P-level presence, CVSS consistency, banned vocabulary, placeholders, internal IDs, table integrity, summary length, weak impact language, sentence caps, and it **errors** on a "what is not claimed" or duplicate-differentiation section.

## Bugcrowd fields

| Field | Source |
|---|---|
| Title | Title field, from the base |
| Target | Exact in-scope target identifier |
| VRT | Category / subcategory |
| Severity | P1 to P5, matching the rationale |
| CVSS | Full vector, if the form asks |
| Description | `DESCRIPTION.md`, at most 24,500 characters |
| Steps to Reproduce | The steps section |
| Expected Result | Expected outcome, stated in the body |
| Actual Result | Actual outcome, stated in the body |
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
templates/bugcrowd-description.md
templates/trimming-guide.md
templates/metadata-block.md
examples/worked-p2.md
scripts/check_report.py
```

## Handoff

The description is ready when:

- it derives from a complete base report and keeps every proven number;
- the claim fits one sentence;
- the VRT category is exact or the fallback is explained;
- the P-level matches the demonstrated impact, with a rationale if it differs from the VRT default;
- the body carries no "what is not claimed", duplicate, or OOS section;
- the length is between 24,100 and 24,500 characters;
- the package reproduces from the description alone;
- the linter passes.

Then stop. The operator files.
