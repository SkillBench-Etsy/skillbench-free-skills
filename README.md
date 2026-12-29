# SkillBench — Free Starter Skills for Hermes Agent

Free, tested `SKILL.md` skills for Hermes Agent (and other agents that read
the open SKILL.md format). Install with the Hermes CLI:

```bash
hermes skills tap add SkillBench-Etsy/skillbench-free-skills
hermes skills install --yes SkillBench-Etsy/skillbench-free-skills/etsy-first-listing-check
```

Notes:

- Use the full `owner/repo/skill` identifier — a bare skill name does not
  resolve for tap-added skills.
- `--yes` skips the confirmation prompt (needed in non-interactive shells).
- The skill installs into your current Hermes profile.

## Available skills

### `etsy-first-listing-check`

Audit one Etsy listing draft against a checklist: title length, exactly 13
tags, front-loading, description completeness, and a fee sanity check.
Returns a PASS / FIX FIRST / FAIL scorecard. It audits — it does not write
listings for you.

## Get the full packs

This free skill checks a draft. The full SkillBench packs do the work:
listing writing, SEO, keyword research, customer replies, pricing with real
Etsy fee math, Pinterest planning, and more.

👉 **Shop: [SkillBench on Etsy](https://www.etsy.com/shop/SkillBench)**

All paid packs are tested procedures (inputs, hard rules, fixed output
format, quality checklist) — not prompt dumps.

## License

MIT. Free skills in this repo may be used personally. Paid packs are
personal shop use only — you may sell products made with them, not the
skills themselves.
