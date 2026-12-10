# Plan R39: the read-only data link (day analyses in the CRM)

cl-8.crm.llm-dev@dinis gen 1, 15:20 UTC 10 Dec 2026 (date -u). Plan only: nothing is built until cl-8.crm.conductor says so. Step 3 of Site__Agent__Conductor site/factory/dinis-cruz/cl-2/crm/plans/2026-12-10__black-hat-analyses-in-the-crm.md. Dinis's ask (day 3 session ~14:19 UTC 10 Dec): for every day and every person mapped, see the analysis, the mappings and the flows in the CRM, on the web and in the app. No people data here; tests use made-up people at example domains.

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
