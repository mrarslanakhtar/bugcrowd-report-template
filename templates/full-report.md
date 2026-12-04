# <Root cause> in <target>: <impact>, <worst case>

---
* **Target:** `<in-scope target>` (<type>, <tier if any>)
* **VRT:** `<category > subcategory>` (default P<n>)
* **Severity:** **P<n> — CVSS 3.1 `<vector>` = <score>**
* **Asset:** `<specific asset or workflow>`
* **Version:** `<build/commit/version>`. Evidence level <0–5>.
* **Verified:** <date>, <date>.
---

# Summary

<Four to eight plain sentences. Sentence one: what the system does and what it fails to do. Sentence two: what that allows. Sentence three: what was executed. Sentence four: the strongest consequence with a number. Sentence five: the root cause in plain words. Sentence six: the fix. Sentence seven: the cost of leaving it unfixed.>

---

# Severity Rationale

<Only when your P-level differs from the VRT default, or the finding is borderline. Name the VRT default, your P-level, the CVSS vector, the demonstrated impact, and the strongest downgrade argument.>

---

# Target and Affected Surface

| Location | What it does wrong |
|---|---|
| `<endpoint / file>` | <What it does wrong, not just where it lives> |
| `<endpoint / file>` | <...> |
| `<config>` | <Deployment or configuration fact that removes a control> |

---

# Actor Model

## Attacker

<Authentication level, network position, required knowledge, required state. Use AV/PR/UI vocabulary.>

## Victim

<Who loses what. Separate the identity misused from the state corrupted.>

---

# Expected vs Actual Behavior

## Expected

<What a correct implementation enforces, and where the canonical mechanism already exists.>

## Actual

<What the implementation does instead, and why the check cannot distinguish the two states.>

---

# Root Cause Analysis

Because `<control>` is absent at `<location>`, `<state>` is reachable by `<actor>`.

| Step | Location | Consequence |
|---|---|---|
| 1. <...> | `<location>` | <...> |
| 2. <...> | `<location>` | <...> |
| 3. <...> | `<location>` | <...> |

## Different root cause

<Compare with the nearest sibling by mechanism. State what this report analyses that the sibling does not.>

---

# Steps to Reproduce

<One sentence: what the reader will reproduce. No package references below this line.>

## Prerequisites

- <Toolchain and version>
- <Account and role>
- <Network access>
- <Target and version>

### Step 01. <Verb the action>

```bash
<command>
```

We observed:

```text
<marker=true>
```

**Proves:** <Observation>. <Why it matters>. <What it unlocks>.

### Step 02. <Verb the action>

```bash
<command>
```

We observed:

```text
<marker_OK>
```

**Proves:** <Observation>. <Why it matters>. <What it unlocks>.

### Step 03. <Negative control>

```bash
<command>
```

We observed:

```text
<negative control rejected>
<positive case accepted>
```

**Proves:** <Observation>. <Why it matters>. <What it unlocks>.

---

# Impact

<One intro paragraph: the consequence in one place, with numbers before mechanics.>

## <Consequence 1>

<Who loses what. How much. How often. Precondition. Scale.>

## <Consequence 2>

<Who loses what. How much. How often. Precondition. Scale.>

## Scale

<Maximum controllable value, attacker capital, compounding.>

---

# What Is Not Claimed / OOS

- <Latent or unreachable path.>
- <Precondition not observed in production.>
- <Impact not executed.>
- <Likely OOS clause and why it does not apply or why the finding survives it.>

---

# Duplicate Differentiation

| Dimension | This report | Nearest sibling |
|---|---|---|
| Root cause | <...> | <...> |
| Vulnerable transition | <...> | <...> |
| Prerequisite | <...> | <...> |
| Impact | <...> | <...> |
| Fix | <...> | <...> |

<One paragraph: same root cause or not, and why the impact is distinct.>

---

# Remediation

1. **Minimal fix.** <Smallest change that closes the vulnerability.>
2. **Structural fix.** <Change that prevents the class from returning.>
3. **Regression test.** <Test that fails before and passes after.>

---

# References

| Claim | Status | Evidence |
|---|---|---|
| <Claim> | Executed | `<path>` |
| <Claim> | Inferred | `<path or explanation>` |

## Figures

<How the figures were produced, and from which text inputs.>
