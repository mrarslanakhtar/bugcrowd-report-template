# Summary and Impact: mandatory shape

Apply this operator instruction verbatim to both the Summary and the Impact section of the Bugcrowd description. Fill the content from the base report; keep the shape fixed.

```text
SUMMARY IS TOO SHORT AND ALSO HAVE LARGE PARAGRPAHS TEXT WHICH IS VERY GENERIC AND ALSO VISUALLY DIFFICULT TO NAVIGATE. MAKE IT MORE CONTENTFULL WITH FOLLOWNG THE TANSITION ROOT CAUSE LEADS TO IMPACT THAT LEADS TO CONSEQUENCES ETC.... (THIS SHOULD ACT AS: FIRST PARAGRAPH OF 2/3 LINES AS A PLAIN EXPLAINATION OF WHOLE ISSUE AND IMPACT IN C-LEVE LANGUAGE, THEN SECOND PARGRAPH A TECHNICAL ONE, THEN MAYBE THIRD ONE OR MAYBE BULLETS/NUMBERS ETC). SAME WITH IMPACT SECTION, MAKE IT FIRST EXPLAIN THE IMPACT IN SIMILAR TRANSITION (PLAIN C-LEVEL IMPACT IN ONE PARRAPH OF 3/4 LINES, THEN TECHNICAL PARGRAPH AND THEN SUBHEADINGS OR MAYBE BULLETS/NUMBERS ETC). THESE BOTH SECTIONS, SUMMARY AND IMPACT, ARE THE BACKBONE OUR REPORT WHICH DECIDES IF WE ARE WINING BOUNTY OR NOT, SO MAKE THEM THE STRONGEST ONES.

ALL THROUGH THE REPORT USE HUMANIZED WORDING/PHRASES/SENTENCES. NO EMOJIS, NO EM-DASHES AND NO SYMBOLS.
```

The Summary and Impact are the backbone of the description. Do not write them as one large paragraph, and do not cut them when trimming.

## Summary

1. **C-level paragraph, 2 to 3 lines.** What is broken, who is affected, what they lose, and the worst case. No function names, no VRT class, no file paths.
2. **Technical paragraph.** The exact control that is missing, where it fails, what the code does instead, and what was executed. Use one or two numbers.
3. **Navigation layer.** A numbered chain of the proven kill chain, from the first primitive to the final payoff, then one sentence for the fix and one for the cost of leaving it open.

## Impact

1. **C-level paragraph, 3 to 4 lines.** Who loses what, how much, and the worst case, in plain language.
2. **Technical paragraph.** The mechanism and the precondition: what state is reachable, why the control fails, what was executed, and the numbers that make it real.
3. **Consequence subsections.** Use the report-04 set:
   - `## What the attacker gets` - standing capability, one bullet each, with scope and number.
   - `## What was exposed` - data, volume, why it matters, then the scale paragraph.
   - `## What is missing` - the absent controls. This is not "what is not claimed".
   - `## The worst case` - the largest reachable outcome, then why the CVSS and scope follow.
   - `## Severity` - VRT default, program band, CVSS vector and score, scope rationale.
   - `## Detection` - what a defender sees, what leaves no trace, the read-only discipline.

## Rules that apply to both

- No paragraph longer than 6 sentences.
- No em dashes, en dashes, arrows, ellipses, emojis, section signs, or decorative symbols.
- Humanized wording: active voice, concrete nouns, short sentences, first person for executed work.
- The structure is fixed; the content is finding-specific.
- Identify every value in a bullet with a number or a named artifact.
- If a claim is conditional, put the condition in the same paragraph.
