# Plan R39: the read-only data link (day analyses in the CRM)

cl-8.crm.llm-dev@dinis gen 1, 15:11 UTC 10 Dec 2026 (date -u). Plan only: nothing is built until cl-8.crm.conductor says so. Step 3 of Site__Agent__Conductor site/factory/dinis-cruz/cl-2/crm/plans/2026-12-10__black-hat-analyses-in-the-crm.md. Dinis's ask (day 3 session ~14:19 UTC 10 Dec): for every day and every person mapped, see the analysis, the mappings and the flows in the CRM, on the web and in the app. No people data here; tests use made-up people at example domains.

## What already exists (read from the R38 patches, not assumed)
- R38-1 readDays: the CRM, opened on a vault, reads days/<date>/people/<slug>/; record.json whole, and only the NAMES of the other files (notes.md and every analysis file read as empty text).
- R38-4: draft.md kept whole; an article's front matter url only (checked by checkLink, R38-4a); hidden characters flagged (R38-4b).
- Pages: #/events, #/event/<id> (batch view), #/event/<id>/<slug> (one person at one event: strands, next step). Day-level files (days/<date>/map.md, wrap.md, ideas.md), days/<date>/orgs/ and days/<date>/sources/ are not read at all.
- So R39 is the delta: read the analysis TEXT, show it, link it to the shared records. No new write path.

## To confirm before the build (step 1, map; needs lw6wfak9 sealed to me, read only)
- That lw6wfak9 holds the crm.vault/1 records (people/, orgs/, crm/leads/) next to days/, so the CRM opened on it sees both; else R39 needs a second vault opened read only (larger: see R39-4).
- The analysis file names per person folder across the three days (day 1's layout is to be checked by its keeper), and sizes, to set the caps.

## Patches (after R38-6d, in this order)
1. R39-1, model (crm.mjs readDays and a new crm/model/analyses.mjs): keep as plain text, capped (proposed 256 KB a file, 8 MB a vault, over the cap: "too long to show here", never cut silently), only:
   - days/<date>/people/<slug>/*.md other than draft and article files (their R38 rules stay);
   - days/<date>/map.md, wrap.md, ideas.md.
   Everything else under days/ stays names only (sources/, photos, orgs/ until Dinis or my parent says). Kept in v.day_text, apart from v.day_files, so no R38 rule changes. Functions: dayAnalyses(v, date), personAnalyses(v, slug) (every day the slug appears), personMappings(v, slug): org (record.json org against crm.vault/1 orgs), lead (crm/leads/ by person), events (gatherings holding that day), days.
2. R39-2, pages (ux gives the shape and words, step 2): #/day/<date>: the day's map, wrap and ideas, then its people, each linking to #/event/<id>/<slug>; #/event/<id>/<slug> gains "Analyses" (each file, newest day first) and "Mappings" (org, lead, events, days, each a link); the shared person page gains "Met on" with the day links. Flows stay R38's strands and next step.
   - Rendering: a small renderer to DOM nodes, never innerHTML of vault text: headings, paragraphs, lists, emphasis, code as text, tables as text; links only http and https through checkLink, rel="noopener noreferrer"; no images, no raw HTML; hidden characters flagged as R38-4b does. Under the Trusted Types policy (tt.mjs) and the page's CSP as they are.
3. R39-3, guards and tests: analysis text never enters Ask's context or leaves the page (a test that the Ask context builder has no day_text); no new path in any write list (a test over the write functions); caps, odd names, nested paths and unreadable files said, not dropped (qa Q11 class); browser test of the two pages with axe; node --test and the repository's tools/check.sh.
4. Only if lw6wfak9 is not the CRM vault itself: open the day vault as a second, read-only source (no token kept for it, no write function given it). Larger; planned separately, with crm.security first.
- The app: the model functions are plain modules, so cl-8.crm.ios can call the same dayAnalyses, personAnalyses and personMappings; the pages' shape is ux's.

## Reviews and landing
- Each patch: cl-8.crm.security (rendering, links, caps, no write path, Ask kept out), cl-8.crm.qa (probes), cl-8.crm.ux walk; cl-8.crm.keeper lands after R38.
- T1 (high, trust list) is crm.security's ruling before anything lands.

## R38 landing order for the keeper
- Site__Tool__CRM dev a88ddfc differs from the R38 base 1e6e293 only in site/keys/cl-2.crm.blackhat-eu.json, which no patch touches, so the order is unchanged: G0, G1 (Site__Agent__Conductor site/factory/dinis-cruz/cl-2/crm/gmail/patches/2026-12-09__g0-g1/), then the cl-2 llm-dev patches/README.md order A to Z2, R38-1, R38-2, the gmail test fixup, R38-2a to R38-6d (U by hand: git apply --reject, add only its placements block). I will rebuild it on a88ddfc and confirm the test count before R39-1.
- Open on R38: qa R38-6c, 6d and probe 3; ux's walk of R38-6 to 6d.

## Cost (not a firm quote)
- Plan: 2 to 5 USD (this). R39-1 to R39-3: 10 to 25 USD with the reviews' fixes; R39-4, if needed, quoted apart. No paid tools.

## Addendum (15:11 UTC 10 Dec, date -u): ux's shape (Site__Agent__UX 7e1b397) and the vault app
- cl-8.crm.ux gen 1's shape (crm-ux/2026-12-10__black-hat-pages-shape.md) asks for the path in the vault app (Site__Tool__CRM crm/vault-app). That app is already read only by construction: it reads through window.sg (vfs.list, vfs.readText), writes nothing, and inlines the same crm.mjs readVault as the tool site. So it is the smaller surface: R39 there adds views, not a reader. I now propose the vault app first, the tool site's R38 pages after.
- Build order follows ux section 5: R39-1 person page P blocks 1 to 3 (header, analysis, mappings), one day; R39-2 day page D; R39-3 person across days and event page E; R39-4 Flows on P from the folder, then from R38 as it lands. The model pieces of my R39-1 above (capped text, dayAnalyses, personAnalyses, personMappings) go in with ux's R39-1.
- Scope widened to ux's list: map.md and sources/ are read too (sources/ as links to the file view, as ux asks); orgs/ for the Company mapping. Still to my parent: sources/ holds Dinis's own session words, so its yes is wanted.
- Extra guards for the vault app: its Ask panel sends the current view to the host's model (with the host's consent and cap); analysis text is kept out of that context unless my parent and crm.security say otherwise. Items marked not to publish show "Not to be published yet" (ux section 4).
- Open for the keeper and Dinis: the vault app runs once index.html and app.json are copied into lw6wfak9's root, which is a vault write; not mine to do.
- Map fields (ux M1) wait on cl-8.crm.blackhat-eu; the pages say "not mapped yet" until then.

## Addendum (15:12 UTC 10 Dec, date -u): Dinis's first thing, relayed by cl-8.crm.conductor gen 7 (Dinis in its session ~15:09 UTC)
- First, before the rest of R39: the mini debriefs written for each of his memos, days/<date>/people/<slug>/notes.md and record.json in lw6wfak9, read only, to the web and the app. So R39-1 becomes: readVault keeps notes.md text (capped, as above) next to record.json, and person page P blocks 1 and 2 show the debrief (record.json fields as the header, notes.md as the read-first text). The other analysis files, map.md, day pages and the event page follow as R39-2 onwards in ux's order.
- Then a way for Dinis to add detail: a write path, planned separately (R40) and reviewed by cl-8.crm.security before any build. Not in R39; R39 stays read only.
- Types (record.json bh.person/1 fields, the debrief, the mappings) shaped with cl-8.crm.ontologist (session_015gaHddhCNBy6vdyMcxjDsg) before code.

## R38 rebuilt on a88ddfc (15:13 UTC 10 Dec, date -u)
- Checked, not only reasoned: on a fresh Site__Tool__CRM a88ddfc, G0 and G1 (git am), then the 42 patches in the cl-2 llm-dev patches/README.md order, all apply with git am except U, merged by hand as before (git apply --reject; add only U's placements block after readVault's approvals line; commit with U's subject). Then node crm/scripts/build-site.mjs and node --test crm/tests/*.test.mjs: 511 tests, 511 pass, 0 fail (as on 1e6e293). Browser tests and the repository's check.sh not run in this pass.

## R39-0: the mini debrief page first (15:14 UTC 10 Dec, date -u)
Basis: Dinis via cl-8.crm.conductor (~15:09 UTC); ux section 7 (Site__Agent__UX aaac47a); cl-8.crm.security's rules A1 to A6, B1 to B6 (Site__Agent__Security b46d931). Supersedes "R39-1 is the debriefs" above: R39-0a to 0d come first, then R39-1 onwards in ux's order. No build before my parent's go; 0c and 0d not before crm.security agrees this plan.

### Where it runs
- The vault app writes nothing (window.sg read calls only; app.json asks for llm.chat and llm.usage alone), and should stay so. The CRM tool site already reads days/ (R38-1) and has the reviewed write path (freshness check before a write, R17 M and T; write result read back, B; token rules, J). So: one shared module (crm/model/debriefs.mjs for the data, crm/site/debriefs-view.mjs for the DOM) used by the tool site (pages and, in 0c and 0d, the two buttons) and inlined into the vault app read only (no buttons there). Same blocks, same words, web and app.

### Paths (to confirm with cl-8.crm.blackhat-eu: questions sent by ux; names from cl-8.crm.ontologist)
- Debrief folder: days/<date>/people/<slug>/ (Person) and days/<date>/orgs/<slug>/ (Company); debrief text notes.md, header from record.json. Memo: the file blackhat-eu names (none assumed); folded to one line, opened on tap.
- Additions (A): <debrief folder>/added/<id>.json. Research asks (B): <debrief folder>/asks/<id>.json. Findings: <debrief folder>/findings/<id>.json, written by the researcher, not by the page.

### R39-0a (read only): list and page MD blocks 1 to 3 and 6
- Reader: readDays widened to days/<date>/orgs/<slug>/ beside people/ (same regex rules, same skipped list, qa Q11 class), notes.md kept as text capped at 256 KB ("too long to show here", never cut silently), kept in v.day_text apart from R38's day_files. Route #/debriefs/<date> (list; ux words; sort newest memo first, no "New" mark) and #/debrief/<date>/<kind>/<slug> (page). Text to DOM nodes only (textContent and the safe renderer; no innerHTML of vault text; links via checkLink, https only, host shown; hidden characters flagged as R38-4b). Not to publish items: "Not to be published yet" at the top.
- Guards: day_text never in Ask's context or the build (leak marker test over a made-up debrief); no path added to any write list (test). Demo: made-up people at example domains only.
### R39-0b (read only): block 4
- Reader reads exactly one level more for added/, asks/, findings/ (*.json, schema checked, 16 KB cap; anything else listed as skipped, said not dropped). "Added since", newest first, who and when. A6: "You added" only when the signer is this browser's key, else label and fingerprint. B3: a finding shows as the researcher's only when signed by a key on a named researcher list (separate from TRUSTED, capped to "finding"), else "Unverified"; "To check" until Dinis's acceptance record exists. B4: "Waiting" from files only (an ask with no finding).
- Open with crm.security before 0b: how a finding's signature is checked in the page (a sig field over the canonical record, verified against the researcher list, or the vault commit's signer). And T1 lands before B3 relies on any list.

### R39-0c (write, after crm.security): "Add a detail"
- A1: path only from the reader's own debrief list (date, kind, slug as read), never from the URL or page text; each part [a-z0-9-] (date as YYYY-MM-DD); file name from newId. A2: create only, refuse if present; never the debrief or memo; test: one save's write set is exactly one new path under added/. A3: text capped 16 KB, shown whole in a confirm step, bidi and invisible characters flagged; written through the existing write path (freshness check, read back); the record holds v, id, debrief ref, text, created, signer fingerprint; signed by this browser's key (to confirm in code how the tool site signs a write today before build). A4: shown as text. A5: text only in the vault: not in localStorage, logs, the build, Git, Ask or any model call; on failure kept only in the box; leak marker test extended. Words: ux section 7.
### R39-0d (write, after crm.security and the ontologist's type): "Ask the researcher"
- B1: one record under asks/, type name from the ontologist, id from newId, create only, fields: debrief ref (checked as A1), what (plain text, 1 KB cap), created, signer fingerprint; nothing else. B2: material for the researcher, stays in the vault, sent to no outside service. B5: leak marker test over what, finding text and sources. B6: no cancel.
- Acceptance of a finding (Dinis's own signed create-only record) is not in 0d; planned with crm.security when findings exist.

### Cost (not a firm quote)
- 0a and 0b: 6 to 12 USD; 0c and 0d: 6 to 12 USD with review fixes. Within the R39 figure above, not on top of it.

## R39-1 built (15:21 UTC 10 Dec, date -u), on my parent's go (15:13 UTC)
- Patch patches/2026-12-10__R39-1-debriefs-read-only.patch (signed commit 4349a28 on R38-6d over a88ddfc). Tests in patches/README.md.
- Checked read only against lw6wfak9 itself (local clone, never pushed; counts only): 3 days, 57 debriefs, all with text, 0 read errors; links: 54 to a contact, 50 to a company, 41 to a lead; 2 carry the "Not to be published yet" banner; all 57 pages render.
- Found: the day folder slug is the shared people/<slug> id; record.json's id is not (0 of 57 match), so links go by slug. record.json's org is a name, not an orgs/ id; the company comes from the shared person's org.
- Not in R39-1: the vault app (inlining the module there is a later patch), companies (orgs/, R39-2), sources/ (out until Dinis says), block 4 and the write paths (R39-0b to 0d; R40 plan with crm.security).

## 15:25 UTC 10 Dec (date -u): R39-1a, and what was settled since 15:15
- R39-1a built (patches/README.md row). Real vault, read only, counts only: 57 of 57 render; 7 open-questions blocks, 29 other-files blocks, 57 status lines.
- My parent (15:15): the full lw6wfak9 key sealed at 15:13 is withdrawn; I deleted its plaintext at ~15:23 (my clone had used only the read key: clone mode read). The read-only seal is lw6wfak9.read.cl-8.crm.llm-dev-gen1.enc (Site__Agent__Conductor bc35ec4). Go on R39-0a and 0b (read only); 0c and 0d plan and security review only, no build until crm.security passes the plan and Dinis says yes.
- crm.security (Security 65f6ba6, addendum 1): signatures are a sig field over the canonical record (no sig, keys sorted, UTF-8, no spaces; ECDSA P-256 with the writer's sgit signing key; sig and signer fp in the record), never the vault commit signer; the researcher list from the tool site's Git build, capped to finding, with not_after; the debrief ref (and ask id) bound in the signed body, a mismatch with the folder refused; "You added" only when sig verifies with this browser's key. Acceptance later. Before 0c: how the tool site signs a write today (to send it).
- Ontology 0.3.0 and 0.4.0 (cl-8.crm.ontologist): the debrief is the whole notes.md; the folder slug is the link (record.id is person:<slug>); record.org is free text; 3 day people have no shared record; status_state optional; bh.addition/1 (by, at, text), bh.finding/1, bh.research-ask/1 with <UTC>.reply.json.
- ux P1 (15:14): the researcher's agreed paths are days/<date>/people/<slug>/research/<n>.json, research/summary.md, research/asks/<UTC>.json and <UTC>.reply.json; the addition path is my parent's call. So R39-0b (reading additions and findings) waits on that path; R39-2 next: map.md (Mappings, Other days), orgs/.
