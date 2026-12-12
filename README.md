# Bugcrowd Report Template

A portable skill for deriving the Bugcrowd **description** from a completed base report. It trims to the 24,500 character cap, keeps the report-04 spine (Summary, The target, Steps to Reproduce, Impact, Remediation, with an optional Bounty request), applies VRT and P1–P5 rules, and lints the result. The full report is authored by `report-director`; this skill does not author it.

Community project. Not affiliated with Bugcrowd.

---

## Why this exists

Most Bugcrowd reports fail for predictable reasons:

- the VRT category is wrong or too broad;
- the P-level is inflated, or the VRT default underrates a real impact;
- the target is wrong;
- the impact is asserted, not shown;
- the reproduction depends on the author's machine;
- the report is closed as OOS or duplicate because it did not address the obvious clause, or because the body gave the triager the rejection for free.

This skill turns those into gates. It is designed to be forked, adapted, and shared.

---

## Quick start

```bash
git clone https://github.com/<your-org>/bugcrowd-report-template.git
cd bugcrowd-report-template
./install.sh
```

`install.sh` copies the skill into the Agent Skills directories it finds:

- `~/.agents/skills`
- `~/.claude/skills`
- `~/.codex/skills`
- `${XDG_CONFIG_HOME:-~/.config}/opencode/skills`
- `~/.hermes/skills` (if Hermes is present)
- `~/.gemini/config/skills` (if Gemini is present)

Use `--link` to symlink instead of copy; `git pull` then updates every harness. Use `--dest DIR` for a custom skills directory.

No personal paths are hardcoded. The skill works on Linux, macOS, and WSL.

---

## Harness compatibility

| Harness | Skill directory | Covered by installer |
|---|---|---|
| Claude Code | `~/.claude/skills` | Yes |
| Codex | `~/.codex/skills` and `~/.agents/skills` | Yes |
| OpenCode | `${XDG_CONFIG_HOME:-~/.config}/opencode/skills` and `~/.agents/skills` | Yes |
| Hermes | `~/.hermes/skills` | Yes, if present |
| Gemini CLI | `~/.gemini/config/skills` | Yes, if present |
| OMP | Reads the shared `.agents` and `.claude` pack roots | Yes |
| Cursor / OpenClaw | Reads `~/.agents/skills` | Yes |

The skill is a directory with `SKILL.md` at its root, so any Agent Skills-compatible harness can load it.

---

## Usage

Load the skill by name:

```text
skill: bugcrowd_report_template
```

Or run the linter directly on the description:

```bash
python3 scripts/check_report.py DESCRIPTION.md --package .
```

Workflow:

1. Read `SKILL.md`.
2. Read the base report from `report-director`. It has no length limit.
3. Choose the VRT category with `references/vrt-and-severity.md`.
4. Pick a class in `references/vuln-classes.md`.
5. Derive the description from `templates/bugcrowd-description.md`, using `templates/trimming-guide.md`.
6. Run the linter; the cap is 24,500 on the description only.
7. Fix errors; justify warnings.
8. Hand off to the operator. The agent never files.

---

## What is inside

| Path | Purpose |
|---|---|
| `SKILL.md` | Protocol, phases, non-negotiables, gates |
| `references/spine.md` | Section-by-section rules and Bugcrowd field mapping |
| `references/vrt-and-severity.md` | VRT selection, P1–P5, CVSS, severity rationale |
| `references/evidence-and-repro.md` | Proof levels, determinism, clean sandbox, attachments |
| `references/voice-and-ai-triage.md` | Humanization and AI-triage resistance |
| `references/duplicate-and-oos.md` | Duplicate taxonomy, OOS decisions, severity downgrade counters (ledger, not body) |
| `references/submission-fields.md` | Bugcrowd form fields and checklist |
| `references/vuln-classes.md` | VRT examples, proof bars, P-level anchors per class |
| `templates/bugcrowd-description.md` | Description skeleton, report-04 spine |
| `templates/trimming-guide.md` | How to trim the base report to 24,100–24,500 |
| `templates/metadata-block.md` | Target / VRT / Severity block for the form |
| `examples/worked-p2.md` | Anonymized description example, lints clean |
| `scripts/check_report.py` | Structural, VRT, evidence, tone, and CVSS lint |
| `install.sh` | Portable harness installer |

---

## Design principles

- **VRT first.** The category is chosen deliberately; the P-level is argued against the default.
- **Three-part backbone:** Summary and Impact open with 2 to 4 lines of C-level impact, then a technical paragraph, then bullets or subheadings.
- **Plain prose:** no em dashes, arrows, emoji, section signs, or decorative symbols in reports.
- **Derived, not authored.** The base report is unlimited; this skill produces the capped description only.
- **Flexible spine.** Report-04 core sections are the floor; add Timeline, Chained impact or Regulatory only when they carry weight.
- **One root cause.** Two mechanisms means two reports.
- **Evidence ledger.** Every impact is executed or labeled inferred.
- **Self-contained steps.** No package references inside the reproduction.
- **Argue strength only.** Negative checks, duplicates and OOS decisions live in the engine ledger and README, never in the body.
- **Optional figures.** A screenshot earns its place; no empty slots.
- **Portable.** No personal paths, no engagement IDs, no dependencies beyond Python 3.

---

## Linter

The linter checks:

- title length, hedging, severity words, `>`;
- heading hierarchy and section separators;
- required report-04 sections, with `# Bounty request` optional;
- forbidden self-killer sections (`what is not claimed`, duplicate differentiation);
- the 24,500 character cap on the DESCRIPTION file only, with a 24,100 target floor;
- `**Target:**`, `**VRT:**`, `**Severity:**` presence (form fields only, skipped for a description body);
- VRT default vs P-level, and the severity rationale when they differ;
- CVSS 3.1 vector/score consistency;
- step self-containment and `Proves:` length;
- unresolved backticked paths;
- banned vocabulary, placeholders, internal IDs, table integrity;
- summary length, weak impact language, sentence/paragraph caps.

Exit code 1 on errors. Warnings are advisory unless `--strict`.

---

## Publishing to GitHub

This directory is already the repo root. To publish it:

```bash
cd bugcrowd_report_template
git init
git add .
git commit -m "Initial commit: Bugcrowd report template skill"
gh repo create bugcrowd-report-template --public --source=. --remote=origin --push
```

Or create the repository in the GitHub UI and follow its push instructions. Colleagues can then:

```bash
git clone https://github.com/<your-org>/bugcrowd-report-template.git
cd bugcrowd-report-template
./install.sh
```

Keep the repository root identical to the skill directory so `SKILL.md` stays at the top level.

---

## Adapting it

- Change the VRT table in `references/vrt-and-severity.md` as the taxonomy evolves.
- Add a class to `references/vuln-classes.md`.
- Add your program-specific OOS clauses to `references/duplicate-and-oos.md`; they feed the ledger, not the body.
- Keep the spine stable; change the modules.

Pull requests welcome. Keep the skill portable: no personal paths, no engagement-specific identifiers.

---

## License

MIT. See `LICENSE`.
