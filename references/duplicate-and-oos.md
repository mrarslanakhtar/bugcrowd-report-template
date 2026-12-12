# Duplicate and Out-of-Scope: ledger and filing notes

Duplicate and out-of-scope risk is real, and it decides whether a report should be filed at all. It is handled in the **engine ledger** and the **README filing notes**, never written into the Bugcrowd description.

Why: a body section that names what is not claimed, or compares itself to a sibling, hands the triager the rejection or the merge for free. The body argues only strength. The negative checks are recorded where the operator can read them and where the triager cannot.

| Where | What goes there |
|---|---|
| Engine ledger | root-cause match, duplicate classification, OOS clauses considered, defender and cold-reader verdicts |
| README filing notes | the same outcome in short form, plus the sibling list and the filing decision |
| Description body | none of it. No "what is not claimed", no duplicate differentiation, no OOS rebuttal |

---

## The root-cause sentence

Write this before anything else, and store it with the ledger entry:

> Because `<control>` is absent at `<location>`, `<actor>` can reach `<state>` and cause `<impact>`.

If the sentence needs an "and", you have two findings. If it names a symptom instead of a control, you have not found the root cause.

| Weak | Strong |
|---|---|
| IDOR on invoices | Invoice endpoint authorizes by a client-supplied `account_id` and never checks ownership |
| Password reset bug | Reset token is stored by token only, so it is valid for any email |
| Rate limit missing | Login endpoint accepts unlimited attempts per account, not per IP |

---

## Duplicate classification (ledger)

| Class | Meaning | Action |
|---|---|---|
| **Exact duplicate** | Same root cause, same target, same impact | Do not file; add evidence to the existing report |
| **Same root cause** | Same mechanism, different endpoint | One report; list instances |
| **Related but distinct** | Different root cause, overlapping symptom | File separately |
| **Distinct** | Different mechanism and impact | File separately |

Compare root cause, vulnerable transition, prerequisite, target, and fix. Do not classify by keyword similarity. Record the class and the sibling in the ledger.

---

## Out-of-scope clauses (ledger decision, not body text)

Use these to decide whether the finding survives the program's scope. Record the conclusion and the clause in the ledger. Do not paste the rebuttal into the description.

### "Rate limiting is missing"

Decide from impact: if the only impact is "many requests", it is P4/P5 or OOS. If it reaches ATO, OTP brute force, or resource exhaustion, the finding survives and the body shows the numbers.

### "Debug information is not a vulnerability"

Decide from the asset: a stack trace with no sensitive value is P5 or OOS. A trace that exposes the ORM query, the database host, or a tenant id, and that the same host reaches, survives as the first step of a chain.

### "User enumeration is OOS"

Decide from the consequence. If the program explicitly excludes enumeration, quote the clause in the ledger and check whether the data class is different.

### "Self-XSS is OOS"

Decide from delivery. A payload stored in a profile and rendered to an admin is stored XSS, not self-XSS.

### "Best practice / missing header"

Decide from attack. If there is no concrete attack, accept P4/P5 or OOS.

### "Requires user interaction"

Decide from the interaction. A victim who only opens a shared document is passive and expected; a victim who must paste is not.

### "Not exploitable in production"

Decide from deployment parity: same build, same headers, same bundle, same API on the in-scope host.

### "Third-party component"

Decide from ownership: the vulnerable library is bundled in the in-scope application, and the unsafe configuration is set by the application.

### "Theoretical"

Decide from execution: the state transition must be executed in the base report, not inferred from code.

### "Known/accepted risk"

Decide from the program's scope and design intent. If the target is in scope and the class is not excluded, the finding survives.

### "Duplicate"

Decide from the comparison table. If it is genuinely the same root cause, do not file it. If the impact is distinct, file it and record why in the ledger.

---

## Severity downgrade counters (used in the body, positively)

Where a triager might downgrade, the body answers with the positive fact, not a rebuttal:

| Downgrade | Positive fact to state |
|---|---|
| "Requires an account" | The account is free and self-service; `PR:L`, not `PR:N` |
| "Requires user interaction" | The interaction is passive or expected |
| "Limited data" | List the fields and the record count |
| "Only affects QA" | State production parity, or accept the QA discount |
| "Compensating control" | The control is bypassed or absent on the path |
| "Rate limited" | The measured impact fits inside the limit |
| "Needs a race" | The race is reliable with N attempts |
| "Admin can fix" | The window before the fix and who is exposed |

These are written as capability and scale in `## What the attacker gets` and `## What was exposed`. They are not written as an OOS section.

---

## QA vs production

- Confirm which target the program expects. Some accept QA findings at reduced priority; some exclude QA.
- If you test QA, prove production parity: same build, same headers, same bundle, same API.
- If production is WAF-blocked, state it in the base and use QA as the evidence.
- Put the target and version in the form fields and the ledger.

---

## Researcher hygiene

- Use a dedicated account, not a personal one.
- Use a plus-address alias or the program's preferred alias.
- Restore account state after the test.
- Do not leave test objects visible to other users.
- Do not access more data than needed to prove the claim.
- Redact other users' PII in screenshots.
- Keep a friendly, factual tone in triage replies.

---

## Pre-filing checklist (ledger)

- [ ] One-sentence root cause, no "and".
- [ ] Nearest sibling identified by mechanism.
- [ ] Duplicate class recorded, with the sibling.
- [ ] Internal finding IDs removed from the description.
- [ ] Likely OOS clause considered and the decision recorded.
- [ ] Target and version in the form fields.
- [ ] Impact quantified beyond the OOS threshold.
- [ ] Defender pass completed; surviving objections recorded.
- [ ] Cold reader named the weakest sentence; it is fixed in the description.
- [ ] The description body carries no "what is not claimed", duplicate, or OOS section.
- [ ] Evidence in the first screen is executed, not read.
