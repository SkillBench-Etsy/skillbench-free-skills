---
name: etsy-first-listing-check
description: Audit one Etsy listing draft against a checklist.
version: 1.0.0
author: SkillBench
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [etsy, listing, seo, checklist, free]
    category: free-starter
---

# Etsy First Listing Check

Audit one Etsy listing draft before publishing. This is a checklist audit only:
it scores what you already wrote and tells you what to fix. It does not write
listings for you, and it does not guarantee sales or ranking.

## When to Use

- You have a draft title, 13 tags, and description ready to publish.
- You want a fast, honest pass before hitting "Publish".
- Don't use for: writing a listing from scratch, pricing strategy, or photo
  planning. Those are separate, paid SkillBench packs.

## Inputs

- Listing title (required)
- The 13 tags (required)
- Description (required)
- Price (optional, for the fee sanity check)

If any required input is missing, ask for it once. Do not guess.

## Procedure

1. Count the title characters. Flag if over 140.
2. Count the tags. Flag if not exactly 13, and flag any tag over 20 characters.
3. Check the first 100 characters of the title: does the main product + buyer
   intent appear there? Flag if the title starts with filler ("Unique!",
   "Perfect Gift For...").
4. Scan tags for duplicates and for tags that repeat the same two words.
5. Check the description for: what it is, who it is for, what is included,
   dimensions/materials (if physical), and an AI disclosure if AI was used.
6. If a price was given, run the fee sanity check: Etsy takes $0.20 listing
   renewal + 6.5% transaction + 3% + $0.25 processing. Show the math and the
   amount the seller keeps. Flag if the seller keeps less than 80%.
7. Produce the scorecard (see Output format).

## Hard rules

- Never invent a price, view count, or competitor claim.
- Never rewrite the listing. Point at the fix; the seller edits it themselves.
- If the seller says AI was used to create the item, require an AI disclosure
  in the description before the listing is scored as pass.
- Do not recommend specific keywords as guaranteed search winners. Label
  keyword suggestions as "try" suggestions only.
- Score honestly: a listing that fails two or more checks is a FAIL, even if
  the seller wants it published.

## Output format

```
VERDICT: PASS / FIX FIRST / FAIL

Scorecard
- Title length: XX/140 — OK / FIX: ...
- Tags: XX/13, longest XX chars — OK / FIX: ...
- Title front-load: OK / FIX: ...
- Tag duplicates: none / FIX: ...
- Description completeness: X/5 sections — MISSING: ...
- Fee sanity: $XX.XX price → seller keeps $XX.XX (XX%) — OK / FIX: ...

Top 3 fixes (in order)
1. ...
2. ...
3. ...
```

## Quality checklist (self-test before answering)

- [ ] Title character count is shown and correct
- [ ] Tag count is exactly verified, not assumed
- [ ] Every flag names the specific fix, not just "improve SEO"
- [ ] Fee math shown only when a price was provided
- [ ] Verdict matches the scorecard (2+ fails = FAIL)

## Example

Input: Title "Beautiful Planner Journal Notebook" (36 chars), 11 tags,
description with no "what is included" section, price $8.00.

Output: VERDICT: FIX FIRST — Tags 11/13 (FIX: add 2 tags), Description
3/5 sections (MISSING: what is included, materials), Fee sanity:
$8.00 → seller keeps $7.25 (91%) — OK.
