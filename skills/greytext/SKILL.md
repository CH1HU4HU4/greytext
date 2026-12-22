---
name: greytext
description: Remove pointless secondary text ("greytext") from websites and web apps — the tiny, muted, uppercase, footnote, eyebrow, helper, reassurance and repeated filler text agents habitually leave around headings, prices, forms, heroes, footers and dashboards. Use whenever CREATING or MODIFYING any website, landing page, webapp, store, dashboard, portfolio or docs/frontend UI; whenever writing headings, pricing, forms, hero or footer copy; when asked to clean up, declutter, deslop, audit, redesign or review frontend text; and whenever a page contains small faint text you cannot justify line by line. Default verdict is DELETE; real buried terms get PROMOTED, niche detail gets RELOCATED one click away, functional operating labels get KEPT.
---

# Greytext

Greytext is any text on a page that does no job. It is usually set tiny (9–13px) and/or muted, uppercase, letter-spaced, or low-opacity — but coloured kickers and copper labels are greytext too if they add nothing. The name describes the *treatment*, because that is where filler hides: small apologetic text around the real content.

Agents produce it from template memory, a symmetry reflex (every section gets eyebrow + heading + muted standfirst + footnote), a trust reflex (reassurance under every button), hedging (asterisked claims, demo disclaimers), and gap-filling (a sublabel wherever whitespace looks unfinished). This skill exists to stop it at creation time and strip it out of existing pages. **Completeness theatre is not a design goal.**

## Core law

**Presumption: DELETE.** Every line of secondary text starts guilty. Whoever proposes keeping a line must pass all four gates, with specifics — not hypotheticals. Failing any gate → delete it from this surface.

1. **Typical-user gate.** Name the *typical* visitor to this page and the decision/task they face *at this exact point*. A defence needing "a user who…" plus an uncommon circumstance fails.
2. **Consequence gate.** Without the line, that typical user would fail their primary task, buy the wrong thing, or be misled about price, commitment, or safety. "They would know slightly less / might appreciate it / it provides context" fails.
3. **No-better-home gate.** The information cannot live on demand — detail page, FAQ, expandable section, tooltip, help link, later checkout step — without harming the typical user.
4. **Non-duplication gate.** It is not already stated elsewhere on the page/screen in stronger form.

Passing all four → **PROMOTE** if mainstream decision information was buried, or **KEEP** if it is a functional label for data the user is operating on. Failing gate 3 with real but niche value → **RELOCATE** one click away. Deleting from the surface is not deleting from the product.

### The 1% Loophole — closed

*"But some users need to know [detail]!"* is almost always true and almost never sufficient. Always-on text taxes 100% of readers to serve a hypothetical few, and faint 11px text is the worst place to serve even those few. Obscure details — edge-case terms, rare configurations, provenance trivia, caveats about unusual situations — belong where the people who need them go looking. If you cannot name the segment, the decision, the moment, *and* why on-demand access fails them, the defence is rejected. An agent inventing a persona who needs its own filler is a conflict of interest, not evidence.

### Verdicts

| Verdict | Meaning |
|---|---|
| **DELETE** | Cut from this surface (and its orphaned CSS/classes). |
| **PROMOTE** | Mainstream decision info: raise to body size (≥14px) and full-strength colour, place beside the price/button/choice it governs. |
| **RELOCATE** | Real but niche: move one click away — FAQ, detail page, disclosure/expandable, tooltip, help, checkout step, settings detail. |
| **KEEP** | Functional operating label/data: chart labels, timestamps, errors, legal lines, screen-reader text. See §Keep list. |

---

## MODE A — Creating a website/webapp

Prevent greytext during the build. Do not write it and plan to remove it later.

### A1. Content inventory before markup

1. List the page's **facts** (prices, terms, limits, shipping, availability, credentials, counts). Each fact gets **exactly one home**, next to the decision it informs. If a fact wants to appear twice, it appears once, promoted.
2. List the page's **decisions** (buy, book, sign up, compare tiers, complete a form…). Every text element must serve one of them, or be navigation/operating data. Text serving neither does not get written.
3. Decide the on-demand layer up front (FAQ, detail pages, disclosures) so niche detail has somewhere to go other than the surface.

### A2. Banned patterns while building (do not write these at all)

- No eyebrows/kickers above headings (§1.1). Headings carry their own meaning.
- No logo sublabels (§1.2). A logo is a name, not a caption.
- No announce/promo bar (§1.3) unless a single, dated, actionable fact truly belongs at top — and even then, prefer placing it at the point of action.
- No trust strip (§1.8), no press/credibility strip (§1.6), no floating badges/cards on images (§1.10), no scroll indicator (§1.11).
- No reassurance line under any form/button (§1.4). If a fact about what happens next exists, write that fact at body size; otherwise write nothing.
- No asterisked claims (§1.5): if a claim needs a footnote to be defensible, don't make the claim.
- No invented stats (§1.21), no was-price/save-pill theatre (§1.13), no generated savings calculations.
- No sublabel under a heading/card/price unless it passes the §0 gates *as written* — differentiating facts and terms only (§1.9).
- No heading-echo standfirsts (§1.12): no paragraph under a heading that paraphrases the heading, restates audience/location already evident, or announces what the UI immediately below visibly does. Do not emit a `section-lead`/standfirst by default — write one only when it carries a gated fact (term, differentiator, unguessable instruction) that is in neither the heading nor the content below.

### A3. Write primary content only, at full strength

- Headings, prices, product names, primary terms: body size or larger, full contrast. Never rely on a muted second line to carry meaning (§2 Promotion List).
- Secondary copy that survives the gates (e.g. a menu dish description, a product differentiator) may be quieter — hierarchy is legitimate — but must still be readable at 100% zoom. Muted ≠ tiny ≠ apologetic all at once.
- One meta line per item maximum (§1.16). One home per fact (§1.7).

### A4. Per-component checks while building

- **Hero:** headline + subcopy + CTAs. Nothing smaller around the edges (§1.11).
- **Pricing:** price + promotes (terms, limits, billing cadence) at readable size beside it. No theatre (§1.13).
- **Forms:** labels, inputs, errors, and only format/consequence instructions the user cannot guess (§1.14). Nothing under the submit button.
- **Cards/grids:** name + differentiating fact. No category echo, no provenance decoration (§1.18), at most one functional badge per item.
- **Footer:** navigation + legal only. No pitch blurb (§1.20).
- **Dashboards/apps:** operating data is welcome (§3 Keep list) — labels, legends, timestamps, context lines. Narration, duplicated data, and reassurance are not (§1.15).

### A5. Pre-ship audit (mandatory, even for brand-new pages)

Run §Detection audits below on your own output before declaring done. Fix hits; do not rationalise them. In particular: repeat-search every number/phrase (§1.7), count eyebrows (target ~0), list every element ≤13px and pass it through the gates.

---

## MODE B — Modifying an existing website/webapp

Strip greytext out of a live page without breaking function, law, or accessibility.

### B1. Inventory before editing

1. Render the page (screenshot at desktop + mobile widths if available). Note vh-hero and paint quirks, but audit from source too — screenshots miss below-fold and hidden-toggle text.
2. Extract every secondary text element: anything ≤14px, muted/low-opacity/uppercase, in `<small>`, captions, footnotes, helpers, badges, strips, bars — plus *any* line that repeats another line regardless of size.
3. Build the fact list: every fact and its occurrences across the whole page/screen (§1.7).

### B2. Classify every element

Assign each inventoried line exactly one verdict using the §0 gates. Produce the audit table (§Report format) *before* editing, so KEEP and PROMOTE decisions are explicit and reviewable. When in doubt: DELETE (surface) / RELOCATE (niche value) — never "keep and shrink".

### B3. Edit rules

- **DELETE:** remove the markup *and* its now-orphaned CSS/classes/inline styles. Don't hide it (`display:none`, opacity 0) — remove it. Check JS that toggles it (accordions, modals, toasts containing fine print: apply the same verdict to their text).
- **PROMOTE:** raise size to ≥14px / body equivalent and colour to full-strength text colour; move adjacent to the governed price/button/choice. Promoting means *more* prominent, never "greytext, but legible greytext". If it doesn't pass the gates, it isn't a promote candidate.
- **RELOCATE:** create/extend the on-demand home (FAQ entry, detail-page section, `<details>` disclosure, help link, checkout step) and replace surface text with at most a short link whose label names the destination ("Allergen information" — not "Learn more"). Verify the destination actually contains the detail.
- **KEEP:** leave working labels untouched. Do not "restyle" kept text into a new greytext system while you're there.

### B4. Preserve (never delete in a modify pass)

- Required legal/compliance text (but PROMOTE if it's buried below readability — legal duty is a reason to enlarge, not to mute).
- Screen-reader-only labels (`.sr-only` / visually-hidden): invisible is the point.
- Form errors and unguessable format instructions.
- Operating data labels: chart legends/axes, KPI labels, feed timestamps, date-range context, table sublabels that carry distinct data (§1.15, §3).
- Anything a user is actively manipulating in an app workflow.

If a KEEP item duplicates stronger text elsewhere, delete the *weaker duplicate*, keep the strong one (§1.7).

### B5. Verify after editing

1. Re-run §Detection audits; expect ~zero DELETE-class hits remaining.
2. Content parity check: every PROMOTE item still present and readable; every RELOCATE destination contains the moved detail; no KEEP item lost.
3. Visual check: screenshot the edited regions at 100%. Look for holes where layout depended on filler (empty badge slots, orphaned dividers/dots, unbalanced cards) — fix layout by redesigning spacing, **not** by resurrecting filler text.
4. Check responsive/mobile: deletions and promotions must hold at small widths; relocated disclosures must be reachable by touch/keyboard.

### B6. Report

Deliver the audit table + changes (§Report format). State counts by verdict. Flag any item you kept against presumption with its gate evidence.

---

## The 21 types — signal, rule, exceptions

Format: **signal** (how to spot it) → **rule**. Exceptions in §Keep/Promote lists prevail.

### 1.1 Eyebrows above headings — DELETE
11–12px uppercase letter-spaced label restating the heading ("HOW IT WORKS" over anything). Delete all; fix headings that need a category. Breadcrumbs in taxonomy UIs are the legitimate version.

### 1.2 Logo sublabels — DELETE
Tiny line under wordmark ("EST. 2021 · PORTLAND, OR", "PHOTOGRAPHY", "ANALYTICS"). The name is the logo.

### 1.3 Announce/promo bars — DELETE
Thin top bar stacking 2–3 promos at 12px. Delete; place any one genuinely actionable, dated fact at the point of action instead.

### 1.4 Reassurance under forms/buttons — DELETE
"No spam, no obligation…", plan/form/newsletter notes in muted small text. Delete. A real next-step fact ("Replies within 1 business day") at body size is the only acceptable replacement.

### 1.5 Asterisk footnotes for big claims — DELETE claim or footnote
Big claim + tiny pale qualification ("94% saw…*", "*112 participants…"). Pick one: claim stands alone at normal size, or claim goes. Never ship the pair.

### 1.6 Fake credibility strips — DELETE
"AS FEATURED IN" faded names, press pills, award-pill rows, 60–75% opacity logos. Delete. A real, decision-relevant credential stated once at full contrast is the narrow exception.

### 1.7 Repeated facts (echo copy) — DELETE all but one home
Same fact (shipping/guarantee trio, availability, review counts, location) 3–5× across a page. One home at full size next to its decision; delete the rest. Detector: search the page for a number/phrase appearing again.

### 1.8 Trust strips — DELETE
Icon-separated band of 5–6 virtue items, usually duplicating bar/stats/bullets above and below. Delete the strip; decision-relevant items already have proper homes.

### 1.9 Sublabels under everything — DELETE by default
Muted second line under every heading/card/price/stat. Finish the sentence: "A typical user comparing these needs this *now*, because without it they'd ___." Differentiators and terms survive (promote/keep); balance, symmetry, and "looks professional" do not.

### 1.10 Decorative badges & floating cards on images — DELETE
Pills over photos ("Dermatologist tested", "EST. 2016"), stacked BESTSELLER+SAVE+NEW tiles, floating mini product cards duplicating the grid. Delete floating cards; at most one functional badge per item ("Sold out").

### 1.11 Hero filler — DELETE
Booking/availability notes under CTAs, NEW/batch chips, photo caption chips, vertical "SCROLL". If it's smaller than the subcopy and repeats headline/subcopy/bar — delete. Scroll hints unconditionally.

### 1.12 Transitional filler sentences — DELETE
Centred muted line bridging sections, narrating the grid below. Delete; rescue embedded facts by promoting them to where they're used, or relocating niche ones.

**Heading-echo standfirsts — explicitly banned in both modes.** A paragraph directly under a heading that either (a) paraphrases the heading or restates audience/location information already evident from the heading or page context, or (b) announces the purpose of UI immediately below that is already self-evident from its controls, steps, or cards. Test: delete the standfirst; if heading + content below still say everything, the standfirst is banned — in CREATE mode do not write it, in MODIFY mode delete it including orphaned `.section-lead` styles. Scope note: this ban targets *echo* leads only. A standfirst carrying a gated fact found nowhere else (a term, a guarantee, an instruction the user cannot guess from the UI) is PROMOTE/KEEP and is not banned by this rule.

### 1.13 Pricing theatre vs terms — DELETE theatre, PROMOTE terms
Was-prices, save pills, "you save $X vs…" boxes → DELETE. Billing cadence, charged-today, pause/cancel, plan limits → PROMOTE beside the price. Test: makes price look smaller = theatre; makes commitment clearer = terms.

### 1.14 Form helpers restating fields — DELETE; errors KEEP
Helpers paraphrasing label/placeholder, "(optional — …)" sub-lines. Delete. Keep errors (specific, at field, readable), unguessable format rules, and consequence text for destructive choices. "(optional)" goes *in* the label.

### 1.15 Dashboard/app helper text — SPLIT
Keep clauses stating consequence/scope/defaults the toggle doesn't show. Delete reassurance clauses ("friendly by default"), trivia parentheticals, and duplicated data (bar + "% left" line; slug + title-under-URL). Legends, KPI labels, timestamps, visitors-counts, date-range context: KEEP — that's operating data, not narration. Screenshots may fail to paint app mains in headless tools; audit these from source/DOM.

### 1.16 Meta under meta — DELETE outer layers
Reviewer name+location+date, role+city+company stacks, domain-under-workspace-under-logo. One line: identity + the one qualifying credential. Keep timestamps only where recency changes meaning.

### 1.17 Labelling the obvious — DELETE
"CALL US" over a number, "12 photos" over a 12-photo grid, "ANALYTICS" over the analytics nav. If the element labels itself, the label goes.

### 1.18 Decorative provenance/category tags — DELETE
Origin tags per menu course, category tags duplicating the active filter, tag pills on every item. Keep only hard constraints users filter by (allergen, dietary, sold-out).

### 1.19 Demo disclaimers & self-cover — DELETE
"All figures are illustrative", "demo workspace", "concept redesign" fine print. Protects the author, not the user. Genuinely illustrative data gets labelled at full size where data lives.

### 1.20 Footer blurbs — DELETE blurb, KEEP legal
Muted footer paragraph re-pitching the hero → delete. Compact legal/copyright/privacy lines → keep (quiet is conventional and functional there).

### 1.21 Invented stats — DELETE
Fabricated hero stats with asterisked labels, invented precision ("4.9 from 3,180 reviews" under 3 testimonials). Delete entirely. Real product metrics keep labels (§3).

---

## Promotion list — burying real terms is the inverse offence

These pass all §0 gates and must PROMOTE (≥14px, full colour, at the decision point), never stay muted-small:

- Retainer/payment-plan terms, billing cadence, amount charged today, pause/cancel terms
- Allergen, dietary, service-charge, and other safety/pricing terms at point of choice
- Tier differentiators (hours, limits, quantities) inside the card/row they differentiate
- Price-per terms ("per guest", "per month") beside the price
- Shipping thresholds in cart (full contrast, §3 keep-but-readable), quota/reset dates in usage UI
- Variant choices (grind, size, format) on the card/checkout option itself

---

## Keep list — small text that earns its place

Do not strip these in either mode:

- Chart legends, axis/data labels; KPI labels; stat labels attached to real current data
- Feed/notification timestamps; date-range and data-context lines under app page titles
- Menu descriptions; product sub-descriptions carrying differentiating facts (ingredients, actives, contents)
- Payment-method badges; required legal/footer lines; visually-hidden accessibility text
- Form errors; unguessable format instructions; destructive-action consequences
- Single-line attribution where accountability matters (author + relevant credential)
- Breadcrumbs and genuine taxonomy labels in docs/apps

Everything here passes the §0 gates: operating data the typical user works with at that moment, with no better home.

## Edge cases

- **Legal/compliance:** required disclosures stay — and get PROMOTED to readable size. "It's legally required" never justifies 10px low-contrast; regulators and users both need to read it. Niche legal detail beyond the required minimum → RELOCATE to a terms page.
- **Accessibility:** never delete sr-only text; never shrink kept text below readable size as a "compromise". A DELETE/PROMOTE decision that breaks keyboard/touch reachability of a relocated disclosure is a failed edit.
- **Dashboards & dense apps:** density is the product. Apply §1.15 split ruthlessly but preserve operating data (§3). When in doubt about a data label, check: does removing it conflate two datasets or hide recency/scope? If yes, keep; if it repeats a visible value, delete.
- **Documentation/help:** headings and labels are navigation. Eyebrows still go; procedural steps, prerequisites, and warnings that prevent errors PROMOTE.
- **E-commerce specs:** differentiating specifications are content (KEEP/PROMOTE); provenance decoration and repeated trust trios are greytext (§1.18, §1.7).
- **Long/secondary languages:** deletion decisions are language-independent; don't keep filler because a translation "looks short".

---

## Detection audits (run in both modes, adapt patterns to the stack)

1. **Repeat search.** Every number/distinctive phrase: occurrences 2+ → DELETE all but the strongest, best-placed one (§1.7).
2. **Eyebrow audit.** Uppercase, letter-spaced lines above headings → DELETE. Healthy count ≈ 0 (§1.1).
3. **Size/type audit.** List elements ≤13px (vanilla CSS: `font-size: 9–13px`, `<small>`; Tailwind: `text-[10px]`…`text-xs`; CSS vars like `--muted`/`--faint` at small sizes; opacity <0.8 text). Each must pass §0 gates or be deleted/relocated. Also scan for class/id names: `eyebrow|kicker|fine|footnote|disclaimer|helper|hint|note|meta|caption|trust|press|badge|announce|sublabel|micro`.
4. **Under-everything audit.** Muted line under *every* heading/card/price/button/form = systematic filler. Delete most; promote differentiators/terms; keep functional meta (§1.9).
5. **Asterisk audit.** Every `*` gets the §1.5 choice.
6. **Badge count.** >1 pill per item, or any badge over a photo → delete extras (§1.10).
7. **Reassurance scan.** Lines whose job is soothing ("no spam", "no obligation", "friendly", "ever", "always", "just…") → DELETE (§1.4).
8. **Echo scan.** Line restates heading/label/placeholder/adjacent element → DELETE (§1.17).
9. **Zoom test.** At 100% zoom, anything requiring magnification must pass all §0 gates (promote or keep) — otherwise it was greytext, however interesting to the 1%.
10. **Standfirst audit.** For every h2/h3, read heading + first paragraph below it as a pair. If the paragraph paraphrases the heading, restates its audience/location, or announces what the controls/steps/cards immediately below visibly do → DELETE (§1.12). Healthy count of heading-echo standfirsts = 0. Standfirsts carrying a gated fact absent from heading and content below pass — do not delete those.

## Agent self-defences — and the ruling

| Defence you'd reach for | Ruling |
|---|---|
| "Some users need to know this detail." | 1% Loophole. RELOCATE one click away; surface DELETE. |
| "It builds trust." | Reassurance is not information. State a real fact at body size or delete (§1.4). |
| "Competitors/pro sites have this." | Costume copying. Templates ship slots, not reasons. |
| "The layout looks empty without it." | Fix spacing/layout. Holes are a design task, not a copywriting task. |
| "It provides context." | Name the typical user's decision that changes. Can't? Delete (§0 gate 2). |
| "It's legally required." | Keep *and PROMOTE* to readable (§Edge cases). Minimum required text only; rest RELOCATE. |
| "Removing it might confuse someone." | Name the typical user, the task failure, the moment (§0 gates 1–2) — or delete. |

---

## Ship gate (both modes — all must pass)

- [ ] Every ≤13px/muted/uppercase element passes all four §0 gates, or is gone/relocated.
- [ ] No fact appears more than once in strong form; repeats deleted (§1.7).
- [ ] Eyebrow count ≈ 0; no announce bar, trust strip, press strip, hero filler, scroll hint (§1.1–1.3, 1.6, 1.8, 1.11).
- [ ] No asterisked claim pairs (§1.5); no invented stats or pricing theatre (§1.13, 1.21).
- [ ] No reassurance microcopy under forms/buttons (§1.4).
- [ ] No heading-echo standfirsts: every heading's first paragraph adds a gated fact not already in the heading or the content below (§1.12 standfirst audit).
- [ ] Buried terms PROMOTED to ≥14px full-contrast at the decision point (§Promotion list).
- [ ] Niche detail RELOCATED and verified reachable in one click/keyboard.
- [ ] Keep-list items intact: errors, legends, timestamps, legal, sr-only text (§3).
- [ ] Orphaned CSS/classes removed with deleted markup; no hidden-text workarounds.
- [ ] Screenshots at 100% (and mobile) checked: no zoom-to-read survivors, no filler-shaped holes.

## Report format (especially for MODIFY mode)

```md
## Greytext audit — <page/app>
| # | Text (short quote) | Location | Type (§) | Verdict | Action / destination |
|---|---|---|---|---|---|
| 1 | "HOW IT WORKS" eyebrow | Hero heading | 1.1 | DELETE | Removed + CSS |
| 2 | "30% retainer secures your date…" | Pricing footnote | 1.13 | PROMOTE | Body size under price |
| 3 | "Ships from Kyoto · est. 2016" | Product cards | 1.18 | RELOCATE | Detail page "Our story" |

Counts: DELETE n · PROMOTE n · RELOCATE n · KEEP n (preserved)
Verified: repeat-search clean · eyebrow count 0 · parity check passed · screenshots at 100%
```

## Worked micro-examples

**Eyebrow + sublabel (CREATE):** ~~"SELECTED WORK" / "A selection of recent weddings"~~ over "Weddings" → just the heading "Weddings".
**Buried terms (MODIFY):** 12px muted "A 30% retainer secures your date. Payment plans available." under pricing → PROMOTE to 15px full-contrast line directly under the package price.
**Repeated trio (MODIFY):** shipping/guarantee/vegan in announce bar + stats + trust strip + modal → keep shipping threshold in cart (promoted, readable), guarantee beside price, delete the other three copies.
**Niche detail (MODIFY):** course origin tags "JAPAN · KYOTO" on every dish → DELETE from menu; provenance story, if real, RELOCATE to the restaurant's story section.

---

*Evidence base: GREYTEXT-MANUAL.md — taxonomy, gate tests, and site examples derived from an audit of 5 blind agent builds (coffee landing page, analytics webapp, photographer portfolio, skincare store, restaurant), with DELETE items marked in red in the visual report. When this skill and a project's own legal/accessibility requirements conflict, the requirements win on preservation — and this skill wins on presentation (promote, don't bury).*
