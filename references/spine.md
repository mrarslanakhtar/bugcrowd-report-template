# The Bugcrowd Description Spine

This is the report-04 structure, adapted to the description file. The description is the paste body: it starts at `# Summary`. The title, target, VRT and severity are separate Bugcrowd form fields. The Bounty request section is optional.

The order is deliberate: a triager who reads only the first screen should know the target, the mechanism, and the impact, in that order, with the proof close behind.

Use `#` for each top-level section, `##` for subsections, `###` for inner notes such as `How it works`. Put `---` before every top-level section after the Summary.

---

## 1. Summary

**Job:** the first screen and the backbone. Write three parts with blank lines between them. Never one wall of text.

**Part 1, C-level (2 to 3 lines).** Plain language: what is broken, who is affected, what they lose, and the worst case. No file names, no function names, no VRT.

**Part 2, technical (one paragraph, 4 to 6 sentences).** The exact control that is missing, where it is missing, what the code does instead, and what you executed. One or two numbers.

**Part 3, navigation (a numbered chain).** The proven kill chain, one line per hop, from the first primitive to the final payoff. Then one sentence for the fix and one for the cost of leaving it open.

Rules:

- Verdict in the first sentence.
- No heading between the three parts.
- No paragraph longer than 6 sentences.
- No "this report", "we will show", "the following sections".
- No adjectives that are not backed by a number.
- No em dashes, arrows, emoji, section signs, or decorative symbols.

---

## 2. The target

**Job:** let the reviewer find the exact control that is missing, and understand what the target holds.

One paragraph: what the target is, why it is in scope, what it holds, and where the in-scope surface links to it. Name the owner and the consequence of losing it.

Then a short `### How it works` chain: the straight line from one request to the final impact, one line per hop. Each hop states the input, the state it becomes, and the mechanism.

Then a table:

| Location | What it does wrong |
|---|---|
| `POST /api/copy` | Accepts every field with no authentication and no control-character validation |
| Log path construction | Places user input into the path unsanitised; an internal newline truncates it |
| Webroot | Serves the written file and executes it |

Rules:

- Every row says what the code does wrong, not just where it lives.
- Include configuration and data-store rows when they remove a control or expose a secret.
- Do not paste more than two lines of code per row.

Finish with one **Root cause.** paragraph: *Because `<control>` is absent at `<location>`, `<state>` is reachable by `<actor>`.* Add one or two sentences on the exact parse or ordering, and the check that never happens.

---

## 3. Steps to Reproduce

**Job:** let a triager reproduce from the description alone, on a clean machine.

Structure:

1. **Opening line.** Read-only statement, and what the reader will reproduce.
2. **## Setup.** Define the base, a fresh tag, and any helper once.
3. **Numbered steps.** `## Step 1 -` … Each: exact command, real result, `**Proves:**` block.
4. **Control.** A negative control that isolates the mechanism as the cause.

Rules:

- Deterministic: fixed tokens, fixed IDs, fixed blocks, stable hashes.
- Every command non-interactive and copy-pasteable.
- Expected output uses machine-readable markers.
- `**Proves:**` is 2 to 3 sentences: observation, relevance, consequence.
- No dependency on `evidence/`, `logs/`, `poc/`, `screenshots/`, or `repro/`. Figure embeds (markdown images) are allowed.
- Figure captions name what the screenshot shows and the input that produced it.

Quick tier: 2 to 4 steps, same rules.

---

## 4. Impact

**Job:** convert the mechanism into loss. Use the same three-part shape as the Summary, then the consequence subsections.

**Part 1, C-level (3 to 4 lines).** Who loses what, how much, and the worst case, in plain language. No code names.

**Part 2, technical (one paragraph).** The mechanism and the precondition. What state is reachable, why the control fails, what you executed, and the numbers that make it real.

**Part 3, consequence subsections.** Use the report-04 set:

| Subsection | Job |
|---|---|
| `## What the attacker gets` | Standing capability, one bullet each, with scope and number |
| `## What was exposed` | Table of data, volume, and why it matters, plus the scale paragraph |
| `## What is missing` | The absent controls, one bullet each. This is not "what is not claimed" |
| `## The worst case` | The largest reachable outcome, then why the CVSS and scope follow |
| `## Severity` | VRT default, program band, CVSS 3.1 vector and score, scope rationale |
| `## Detection` | What a defender sees, what leaves no trace, and the read-only discipline |

Rules:

- Prefer one strong consequence with numbers over five speculative ones.
- If a consequence is conditional, put the condition in the same paragraph.
- Use past tense for executed effects; "would" only for conditional ones.
- Quantify the ceiling: total records, tenants, revenue, or affected population.
- No paragraph longer than 6 sentences.

---

## 5. Remediation

**Job:** make the fix obvious and testable.

Five parts:

1. **Minimal fix.** Smallest change that closes the vulnerability.
2. **Structural fix.** Change that prevents the class from returning.
3. **Secrets fix.** Rotate exposed secrets, encrypt stored secrets, disable debug.
4. **Regression test.** Test that fails before the fix and passes after.
5. **Detect and rotate.** What to treat as disclosed, and what to alert on.

Rules:

- Name the function and the value. No "validate input".
- If the system already computes the value, say "plumb it".
- Do not propose a redesign when a two-line change works.

---

## 6. Bounty request (optional)

**Job:** when the reporter chooses to include it, convert the proven impact into a concrete, respectful ask. It is optional; a description without it is valid.

Shape:

1. **Restate the proof and scale.** One or two sentences with the numbers.
2. **State the band and the ask.** P-level band cap, the bonus that matches the blast radius, the total.
3. **Bullets.** Severity (CVSS and scope), Sensitivity (records and secrets), Proof (N of N live, with control), Regulation (GDPR and other), Standards (OWASP, CWE).
4. **Ask plainly.** One sentence with the amount.
5. **Thank the team.** One closing line, offer of further evidence.

Rules:

- Fill the finding's own numbers. Do not copy another report's amount.
- The ask must sit inside the program's stated band or explain the override.
- No haggling, no threat, no comparison to other programs.

---

## Trimming the base into the description

The base report is unlimited and may carry sections the description does not: metadata block, actor model, expected versus actual, root-cause tables, references. Map them:

| Base section | Description treatment |
|---|---|
| Title, metadata | Form fields. Do not repeat at the top of the body |
| Summary | Keep, tighten to the three parts |
| Target and affected surface | Keep as one paragraph, the chain, and the table |
| Actor model | Fold one sentence into the target or the impact |
| Expected vs actual | Fold into the root-cause paragraph |
| Root cause analysis | Keep the one-sentence root cause; drop the long table unless it carries a number |
| Steps to reproduce | Keep the minimal proving steps and the negative control; merge duplicates |
| Impact | Keep the backbone and the consequence subsections; drop repeated prose |
| What is not claimed / duplicate | Remove. Ledger and README only |
| Remediation | Keep the five-part fix |
| References | Drop from the body; the README carries the index |
| Bounty request (optional) | Keep and fill if present and it fits; omit otherwise |

Never compress the title, summary, VRT selection, or severity justification. The Bounty request is optional and only needs to stay well-formed if present.

---

## Quick-tier compression

| Full section | Quick treatment |
|---|---|
| The target | One short paragraph, no chain |
| Steps | 2 to 4 steps, one control |
| What the attacker gets | Three bullets |
| What was exposed | One paragraph |
| What is missing | Three bullets |
| The worst case | One paragraph with the CVSS |
| Detection | One sentence |
| Remediation | Minimal fix and regression test |
| Bounty request (optional) | Proof sentence, ask, severity and proof bullets |

The description is still derived from the base; quick tier means a shorter base finding, not a smaller cap.
