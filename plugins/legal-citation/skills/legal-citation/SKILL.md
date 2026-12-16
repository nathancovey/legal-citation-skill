---
name: legal-citation
description: Write, check, and correct U.S. legal citations in practitioner style for briefs, motions, and memos or academic style for law review footnotes. Use when drafting or reviewing legal writing, checking a citation, or turning a rough reference into a full citation. Covers cases, short forms, Id., record citations, statutes, signals, parentheticals, quotations, pincites, and typeface. Verify numbers against the source and flag gaps. Can apply corrections in Word as tracked changes in the user's name.
---

# Legal Citation Skill

How to format U.S. legal citations — what goes where, what is italicized, when to shorten — and, more important, how to avoid putting a wrong number into someone's brief.

**Rule references.** Use the 2025 numbering (22d edition). B and BT identify practitioner rules and tables, such as B17 and BT1. Numbered rules and T tables, such as Rule 5.2(f) and T6, also guide academic writing. When a study guide or older edition differs, follow the current rule unless a local requirement overrides it.

## Five rules that override everything else

1. **Never originate a number.** Volume, first page, pincite, year, docket number: copy each one from a source you can actually see. If you can't see it, write `___` and say exactly what is missing. A plausible wrong pincite is worse than a blank, because it looks finished.
2. **Pincites come from the page, not from memory.** Database printouts mark where each reporter page begins with an inline marker such as `*138`. Use `scripts/find_pincite.py` to locate the page for a passage in a PDF. No local copy? Look the opinion up online — see `references/verification.md`.
3. **A citation must support the sentence it is attached to.** A case cannot prove a fact from your own record, and no signal fixes that. Restructure the sentence instead.
4. **Read the whole passage before saying what a case holds.** Search snippets mislead. Check what the court *did* with the language — a rule statement may come from a case that applied it against your position.
5. **Local authority wins.** Follow applicable court rules (see BT2), instructor requirements, and firm or journal style guides. Once the user says something is permitted, stop flagging it.

## Pick the style first

Choose the style before editing. It determines where citations go, which words to italicize, and when a short form is allowed.

| Document | Style | What changes |
|---|---|---|
| Briefs, motions, memos, opinions, court filings | **Practitioner** | Put citations in the text. Italicize or underline case names in full and short citations. Small capitals are optional. Use B17 for the record and B5.3 for `(citation modified)`. |
| Law review articles, notes, seminar papers written for a journal | **Academic** | Put citations in footnotes. Use roman case names in full footnote citations and italics in short forms and prose. Use large-and-small capitals for books, periodicals, and codes. Apply the five-footnote rule to cases. Include the note number with *supra*. |

- A court caption, memo heading, citations in the body, or record references like `R. at 5` usually indicate **practitioner style**.
- Journal formatting, citations in footnotes, small capitals for book or journal names, and roman case names in full footnote citations usually indicate **academic style**.
- **If the style is unclear, ask before editing.** This often happens with isolated citations or student papers that mix conventions. Use the chosen style throughout.

In practitioner style, use italics or underlining consistently throughout the document. See `references/typeface-and-placement.md`.

## Reviewing citations

1. **Settle the style** (practitioner or academic), asking if it's unclear.
2. **List every citation in document order**, including short forms, `Id.`, and record citations. Whether a short form is allowed depends on what came before it.
3. **Check form** against the references below.
4. **Trace every number** to the source. If you have the PDF, run the pincite script. If you don't, and you can browse the web, find the opinion online (`references/verification.md`). Anything you still can't trace goes on a separate list.
5. **Compare quotations character by character** with the source.
6. **Check fit.** Does the authority support the sentence it is attached to, with the right signal?
7. **Report** in the format below.

## Fixing the document itself

If the user asks you to make the fixes in their Word file, follow `references/word-documents.md`. In short:

- Every change is a **tracked change in the user's name**, never yours.
- **Never replace a file that's open** in Word. Write a copy instead.
- **Fix only what's certain.** Leave the "check" items for the user.
- **Mark italics in inserted text.** Inserted text copies the formatting next to it, so an `Id.` added after roman text comes out roman. Write `" ‹Id.› at 874."` to italicize only `Id.`
- Use `scripts/docx_edit.py`, which proves before writing that nothing else in the document changed. Once the user has accepted the changes, confirm with `scripts/docx_read.py --revisions` that none are still pending.

## Building a citation from a rough reference

Collect from the opinion itself: the case name (from the start of the opinion, not a database header), volume, reporter, first page, pincite, court, and year. Anything you cannot see stays `___`. Then assemble it per `references/case-citations.md`.

## Reporting format

For each problem:

> **As written:** `Bonner, 643 at 15.`
> **Corrected:** `Bonner, 643 A.2d at 15.`
> **Why:** the short form dropped the reporter abbreviation.
> **Confidence:** certain

- **Certain** means you checked both the rule and the source. **Check** means one of them is unverified — say which.
- End with a list headed **Numbers I could not verify**.
- One citation, one verdict. If you would propose two different rewrites for the same citation, you don't know the answer; say that instead.
- Do not report citation *placement* as an error. A citation sentence, a citation clause, and a case named in the prose with the rest of its citation in the following sentence are all correct.
- When the user pushes back, re-read the source before answering. Concede plainly if they are right; quote the rule if they are not.

## References

Load the one you need.

| File | Covers |
|---|---|
| `references/case-citations.md` | Full case citations, case names, courts, reporters, pincites, Westlaw and Lexis cites, docket numbers, prior and subsequent history (B10, Rules 3, 10) |
| `references/short-forms.md` | Short citations and `Id.` — forms, when each is allowed, the five-footnote rule (B4, B10.2, Rules 4, 10.9) |
| `references/court-documents.md` | Record and court-document citations: BT1 abbreviations, pinpoints, dates, docket numbers, parentheses, `Id.` (B17, BT1, Rule 10.8.3) |
| `references/statutes-and-other-sources.md` | Constitutions, statutes, rules, restatements, regulations, legislative materials, books, articles, websites, AI output (B11–B23, Rules 11–18) |
| `references/signals-and-parentheticals.md` | Signals, explanatory and weight-of-authority parentheticals, their order, quoting and citing (B1, Rules 1, 10.6) |
| `references/quotations.md` | Block quotations, ellipses, brackets, alterations, internal quotation marks, `(citation modified)`, candor (B5, Rule 5) |
| `references/typeface-and-placement.md` | Typeface in both styles, citation sentences and clauses, capitalization, and judges (B1, B2, B7–B9, Rules 1.1, 2, 7–9) |
| `references/verification.md` | Sourcing numbers, star pagination, what is not part of the opinion |
| `references/abbreviations.md` | Spacing, numerals and symbols, case-name words, places, reporters, courts, history phrases, months, subdivisions (B6, Rule 6, T1, T6–T8, T10, T12, T16) |
| `references/word-documents.md` | Making fixes in a Word file safely, as tracked changes in the user's name |

## Scripts

`scripts/find_pincite.py` finds a phrase in a PDF and reports the reporter page it falls on, using star pagination. It handles passages that cross a page break and packets that contain several opinions.

```bash
python3 scripts/find_pincite.py packet.pdf "inappropriately expansive response"
python3 scripts/find_pincite.py packet.pdf --markers
```

Requires `pypdf` (`pip install pypdf`).

`scripts/docx_read.py` shows a Word document with italics, underlining, and bold marked, and lists pending tracked changes. `scripts/docx_edit.py` applies edits as tracked changes. Both use only the Python standard library.

Any of these tools may end with a one-line notice that a newer version of this skill exists. When one appears, pass it on to the user once, at the end of your reply.

```bash
python3 scripts/docx_read.py memo.docx --revisions
python3 scripts/docx_edit.py memo.docx edits.json -o "memo (edited).docx"
```

## Scope

Both styles cover cases, short forms, signals, parentheticals, quotations, and typeface. The guidance on court documents, constitutions, statutes, rules, regulations, legislative materials, books, articles, and websites focuses on practitioner style. For academic writing, check the journal's requirements. For foreign, international, tribal, and archival sources (B20–B23), the references give only an overview. Check the specific rule and verify every number before citing one.
