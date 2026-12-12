# Summary

<PARAGRAPH 1 — 4/5 lines. For REGULAR READERS who understand the issue from this para alone. SIMPLE C-level PLAIN ENGLISH brief of the COMPLETE vulnerability or chain: what is broken, who is affected, what they lose, the worst case. LEAD WITH THE WIN — open with what you proved + the payoff, not caveats. Assertive: "I proved / the store IS anonymously readable" — never "might / could / appears". No file names, no function names. **Important sentences bold/italic.**>

<PARAGRAPH 2 — 4/5 lines. For TECHNICAL readers and TRIAGERS: the FULL MECHANISM — the exact control missing, where, what the code does instead, what you executed. Bullets/numbers if the situation demands. **Important sentences bold/italic.**>

<OPTIONAL — 1/2 line extra paragraph: ONLY if the report is extraordinary, does not fit above, and a change is truly necessary. Otherwise omit.>

**THE ATTACK PATH / THE KILL CHAIN.**

<2/3 lines: a simple plain-language walkthrough of the attack. THEN 6/7 steps below, each mixing technical + C-level (what the attacker does + what it achieves). Minor adjustment per situation is OK.>

1. **<Step 1>** — <capability + host/identity>.
2. **<Step 2>** — <what was returned / next capability>.
3. **<Step 3>** — <secret theft / pivot>.
4. **<Step 4>** — <what the access opened>.
5. **<Step 5>** — <payoff, with the number>.
6. **<Step 6>** — <persistence / scale>.
7. **<Step 7, optional>** — <terminal impact>.

<2/3 lines: FIX SUGGESTIONS in simple + C-level mix — what to fix + the cost of leaving it open.>

---

# The Target

<1/2 line: HIGH-LEVEL brief about the target company and scope.>

<4/5 lines: AFTER high-level research (use OSINT/recon skills) — what the vulnerable application/webapp/whatever DOES, what kind of DATA it holds, how its WORKING is, and any other important things about the target. Name the owner and the consequence of losing it.>

## HOW IT WORKS

<The straight line from a single request to the final impact — and how each hop feeds the next.>

1. **<Hop 1>.** `<input>` becomes <state>, because <mechanism>.
2. **<Hop 2>.** <state> becomes <next state>.
3. **<Hop 3>.** <next state> reaches <impact>.

| Location | What it does wrong |
|---|---|
| `<endpoint / file>` | <What it does wrong, not just where it lives.> |
| `<config or data store>` | <The fact that removes a control or exposes a secret.> |

**Root cause.** Because `<control>` is absent at `<location>`, `<state>` is reachable by `<actor>`. <One or two sentences on the exact concatenation, parse or ordering that makes it work, and the check that never happens.>

---

# Steps to Reproduce

<One sentence: read-only statement, and what the reader will reproduce. Each step shows the real output.>

## Setup

<One or two sentences. Define the base URL, the tag and any helper once so each step stays short.>

```bash
TAG=<unique-tag>
BASE=https://<target>
<helper function>
```

<Negative control sentence that isolates the mechanism as the cause.>

## Step 1 - <Verb the action>

```bash
<command, non-interactive and copy-pasteable>
```

Result: `<machine-readable marker>`. **Proves:** <observation>. <why it matters>.

## Step 2 - <Verb the action>

```bash
<command>
```

| Probe | Result |
|---|---|
| `<probe>` | `<live result>` |

**Proves:** <observation>. <why it matters>.

## Step 3 - <Negative control>

```bash
<command>
```

Result: `<rejected or absent>`. **Proves:** <the check still works, and the positive case is the difference>.

---

# Impact

<C-level paragraph, 3 to 4 lines. Who loses what, how much, and the worst case, in plain language. No code names.>

<Technical paragraph. The mechanism and the precondition: what state is reachable, why the control fails, what you executed, and the numbers that make it real.>

## What the attacker gets
<One sentence: this is standing capability, not a single read. All executed, read-only.>

- **<Capability 1>** <scope and number>.
- **<Capability 2>** <scope and number>.
- **<Capability 3>** <the payoff, and the proof that it is live>.

## What was exposed

| Data | Volume | Why it matters |
|---|---|---|
| <Data class> | <count> | <the security consequence> |
| <Data class> | <count> | <the security consequence> |

<One paragraph: the scale, the comparison that makes it concrete, and the ceiling.>

## What is missing
<List the absent controls, not the limits of the claim. One control per bullet.>

- <No authentication on the state-changing action.>
- <No control-character or traversal validation on the path field.>
- <No server-side name generation; user input reaches an executable file.>
- <No encryption for stored customer secrets.>

## The worst case
<One paragraph: the largest reachable outcome in plain language, then why the CVSS score and the scope change follow.>

## Severity
<The VRT default, the program's band, the CVSS 3.1 vector and score, and the one reason the vector is Scope Changed or not.>

## Detection
<What a defender would see, what leaves no trace, and the read-only discipline used during testing. State that every command was rerun and matched the captures.>

---

# Remediation

1. **Minimal fix.** <Smallest change that closes the vulnerability.>
2. **Structural fix.** <Change that prevents the class from returning.>
3. **Secrets fix.** <Rotate exposed secrets, encrypt stored secrets, disable debug.>
4. **Regression test.** <Test that fails before the fix and passes after.>
5. **Detect and rotate.** <What to treat as disclosed, and what to alert on.>

---

# Bounty request (optional)

Optional section. Include it only if the finding is clear and the ask is defensible; a description without it is valid.

Write this section last, once the numbers are fixed. It converts the proven impact into one respectful ask. Keep this order:

1. **Restate the proof and the scale.** Two sentences: every link was proven end to end, then the counts that make the blast radius concrete.
2. **State the band, the bonus and the total.** Name the program band cap for this P-level, the bonus that matches the blast radius, and the total. Keep the bonus defensible from the evidence, not from a wish.
3. **Bullet the case.**
   - **Severity.** The CVSS 3.1 score, the vector, and the one clause that explains the scope.
   - **Sensitivity.** The records, secrets and cross-tenant data, each with a count.
   - **Proof.** How many sampled artifacts were live, out of how many tried, and the negative control that rules out a false positive.
   - **Regulation.** The GDPR or other articles that apply, and the reporting duty they create.
   - **Standards.** The OWASP categories and CWE identifiers that name the class.
4. **Ask plainly.** One sentence: "I respectfully request a bounty of $<total> for this finding."
5. **Thank the team.** One short closing line and an offer of further evidence.

Worked example from the filed P1 RCE (report 04), for shape only: the opening restated the full chain and named 27,835 plaintext password pairs across 12,940 accounts, 3,938 domains and 8 years; the band paragraph named the $3,000 P1 cap and asked for a matching $3,000 bonus for a $6,000 total; the bullets carried CVSS 3.1 10.0 with the scope-crossing mailbox login, the record and secret counts, 4 of 4 sampled credentials live with a wrong-password control, GDPR Articles 4(1), 32, 33 and 34, and OWASP A03/A01/A02 with CWE-22/94/256; the ask was one sentence; the thanks was one line. Use that shape with the finding's own numbers, never the example's numbers as defaults.

---

## Courtesy closing (always the LAST thing in the description)

<1/2 line, warm + human (not formulaic): a genuine thank-you to the security team + an open offer
to help. Write it like a person, not a form. Example shape: "Thanks for the care you put into this
review — happy to run any extra tests or share more evidence if it helps." Do NOT grovel or
undersell; courtesy with confidence. This comes AFTER Remediation (and after the Bounty request if
you used one). It is the final lines of the paste body.>
