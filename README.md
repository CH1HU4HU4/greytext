# greytext

Greytext is filler text agents add around websites: eyebrows above headings, tiny muted notes under buttons, footnotes under claims, trust strips, badges on photos, and facts repeated five times in shrinking type.

You get one file here: `SKILL.md`. Load it and your agent deletes that filler while it builds a page, or strips it out of a page you hand it. Real terms move to full size next to the price or button they govern. Niche detail moves one click away into a FAQ or detail page. Labels your users operate on stay put.

## Install

Copy the skill into your agent's skills folder:

```bash
mkdir -p ~/.config/opencode/skills/greytext
cp SKILL.md ~/.config/opencode/skills/greytext/SKILL.md
```

Swap the path for your agent's skills directory. For one project, use `.opencode/skills/greytext/` inside that project.

## Use

```text
Build a landing page for a coffee subscription. Follow the greytext skill in CREATE mode.
```

```text
Audit this pricing page with the greytext skill. Show me DELETE, PROMOTE, RELOCATE, and KEEP verdicts in a table before you edit anything.
```

## The rule

Secondary text starts guilty. It stays on the page with proof on four points. Name the typical visitor and the choice in front of them. Show harm when you remove the line: a failed task, a wrong purchase, a misled buyer. Show no better home one click away. Show no stronger copy of the same fact elsewhere on the page.

Fail one point and the line goes. Argue "some users need this" and the line goes to a FAQ instead. Argue "the page looks empty without it" and the agent redesigns the spacing.

## Verdicts

- **DELETE** cuts the text and its CSS.
- **PROMOTE** moves buried terms to full size beside the price or button.
- **RELOCATE** moves niche detail one click away.
- **KEEP** covers chart labels, timestamps, form errors, legal lines, and text your screen reader needs.

`SKILL.md` carries the full taxonomy: 21 filler types, detection audits, and a ship gate for both modes.
