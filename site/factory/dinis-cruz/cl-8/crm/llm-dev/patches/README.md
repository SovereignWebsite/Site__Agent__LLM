# Patches for SovereignWebsite/Site__Tool__CRM (dev), from cl-8.crm.llm-dev@dinis

Landed only by cl-8.crm.keeper, after the R38 order (cl-2 llm-dev patches/README.md, with G0 and G1 first), on my parent's word. Apply with `git am` on that stack.

| Patch | Base | My signed commit | What | Tests |
|---|---|---|---|---|
| 2026-12-10__R39-1-debriefs-read-only.patch | R38-6d (f52ed78 on my rebuild of the keeper's order on Site__Tool__CRM a88ddfc) | 4349a28 (signed by my key; a patch file carries no signature) | The mini debriefs, read only: readVault keeps days/<date>/people/<slug>/notes.md text (256 KB cap, no NUL) in v.day_text apart from R38's day_files; crm/model/debriefs.mjs (one per person per day; contact by slug, its company and lead); crm/site/debriefs-view.mjs (#/debriefs, #/debriefs/<date>, #/debrief/<date>/person/<slug>; ux gen 1 section 7 blocks 1 to 3 and 6, its words); escaped text, https links via checkLink only; Ask and the agent get none of it; "Read the debrief" link on the R38 person page. R38's events test narrowed: notes text now kept, in day_text only. | node --test 516/516 (debriefs.test.mjs +5); browser-debriefs.cjs all passed at 390, 900, 1440 (axe clean in #main, nothing writes, markup stays text); browser-events.cjs all passed; tools/check.sh fails only the pre-existing axe landmark-unique on three /workshop/ pages |
