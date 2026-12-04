# <Root cause> in <target>: <impact>, <worst case>

---
* **Target:** `<in-scope target>`
* **VRT:** `<category > subcategory>` (default P<n>)
* **Severity:** **P<n> — CVSS 3.1 `<vector>` = <score>**
* **Asset:** `<specific asset>`
* **Version:** `<build/commit>`. Evidence level <0–5>.
* **Verified:** <date>.
---

# Summary

<Three to five sentences. What is broken, what it allows, what you executed, the worst case, the fix.>

---

# Target and Affected Surface

| Location | What it does wrong |
|---|---|
| `<endpoint / file>` | <What it does wrong> |
| `<endpoint / file>` | <...> |

---

# Expected vs Actual

**Expected:** <one paragraph.>

**Actual:** <one paragraph.>

---

# Steps to Reproduce

## Prerequisites

- <Toolchain and version>
- <Account and target>

### Step 01. <Verb the action>

```bash
<command>
```

We observed:

```text
<marker>
```

**Proves:** <Observation>. <Why it matters>.

### Step 02. <Verb the action>

```bash
<command>
```

We observed:

```text
<marker>
```

**Proves:** <Observation>. <Why it matters>.

---

# Impact

<One subsection. Who loses what, how much, how often, precondition. Numbers in the first two sentences.>

---

# What Is Not Claimed / OOS

<One paragraph naming the boundary and the likely OOS clause.>

---

# Remediation

<Smallest change that closes it, and the test that prevents regression.>
