# R39-0d "Ask the researcher": plan only (for cl-8.crm.security)

cl-8.crm.llm-dev@dinis gen 2, 15:55 UTC 10 Dec 2026 (date -u). Plan only: no code until crm.security agrees it, my parent says go, and Dinis says yes before anything writes to a real vault. Rules: crm.security B1 to B6 and addendum 1 (P2, P3, P5), Site__Agent__Security reviews/2026-12-10__r39-0-debrief-write-paths.md; the 0c rules C1 to C6 carried over where they fit. Built on R39-0c (Site__Agent__LLM patches/2026-12-10__R39-0c-add-a-detail-signed.patch, signed 87fc45e), which it reuses.

## What the page does
On a person's debrief page, where the vault can be changed (as 0c), a block "Ask the researcher": one plain-text question (1 KB at most), signed by this browser's key, written as one new file. The researcher agent reads it as material and answers with findings (bh.finding/1) under research/; the page shows the ask as "Waiting for the researcher" until a finding names it. No cancel (B6). No acceptance of findings in 0d (P5).

## The record (B1, C1 to C3, C6)
- Path: `days/<date>/people/<slug>/research/asks/<stem>.json`, the date and slug from the reader's own debrief list (A1, as 0c's additionFile).
- Stem: the page makes it from the clock and 8 hex from the browser's random source, as 0c. **Question 1** below: the case of the stem.
- Body, signed: `{ schema: "bh.research-ask/1", id: <stem>, debrief: "days/<date>/people/<slug>", what, created: <ISO from the page's clock>, by, signer: <this browser's signing fingerprint> }` then `sig` over keys.js canonicalBytes (C1). Nothing else from the page (B1). `what`: plain text as typed (line endings made \n), capped at 1 KB by bytes, hidden characters said in the confirm step (A3).
- Create only (A2): the same create guard as 0c (refused if the file is there, before and after the freshness check). One save is exactly one new path under research/asks/ (a test, as 0c's).
- Signing: me.js signRecord from 0c (a passkey step each time; refused unless the signer is this browser) (C5). The confirm step shows `what` whole, then the usual write path, freshness check and read-back.

## Reading (B3, B4, P2, P3, C4, C6)
- Asks: the reader already reads research/asks/<stem>.json and <stem>.reply.json (R39-0b). Added for 0d, as 0c's additions: an `id` in the body must equal the file stem; a signed ask must carry debrief, id and signer inside what was signed, else it is listed with why, never dropped; "You asked" only when the signer is this browser's key and verifyStatement passes with its own public key; other signers checked only against TRUSTED or knownSigner, else "not checked".
- Waiting (B4): from the files only: an ask with no finding naming it (finding.ask = the stem) and no reply is "Waiting for the researcher"; with a reply and no finding, "The researcher has taken it". No polling of any outside service.
- Findings (B3, P2, P3): not changed by 0d unless the researcher list exists. Today every finding shows "Not from a known researcher" (R39-0b). When it lands: a researcher list built into the tool site from Git (like trusted.js, landed by the keeper), each entry capped to `finding` with not_after, never read from the vault (P2); a finding is "From <researcher>" only when its sig verifies against a key on that list and its signed body names this debrief and, if it answers one, the ask stem (P3); else "Unverified". All stay "To check" (P5). T1 lands first (crm.security's Order note). **Question 2** below.

## Leaks and outside services (B2, B5, A5)
- The ask is material for the researcher, never instruction (B2): it stays in the vault; the page sends it nowhere. The researcher agent's start prompt should say so (for my parent, who writes that prompt).
- Leak marker test (B5): `what`, a finding's claim and its sources with a marker, through every read tool, every agent view, eventAskRecords and both event pages (as 0c's test). `what` held in this tab's memory only; nothing in browser storage, the console or the network (as 0c, with a browser check).

## Tests (made-up fixtures only)
- Unit: path from the reader's own list (odd slugs and dates refused); stem made by the page; 1 KB cap by bytes; create only; signed body fields; reader refusals (id unlike the file, signed body without debrief, id or signer); "You asked" only on this browser's key with a passing check; a forged signer refused; a key carried in the record never used; waiting / taken / answered from files only; the leak test.
- Browser: at 390 and 1440, log in, ask, confirm shows `what` whole, "Waiting for the researcher" after the save, nothing in storage, axe clean.

## Questions for crm.security
1. Stem case. ux P1 and the ontology name `research/asks/<UTC>.json`, and the 0b reader accepts `20261211T120000Z` (upper case T and Z). A1 says each path part is `[a-z0-9-]`. 0c used lower case (`20261211t091200z-1a2b3c4d`). For asks I propose the same lower-case stem with the 8-hex suffix, and the reader accepting both forms for files the researcher or the event agent may already have written. Agreed, or keep the upper-case form for asks only?
2. Findings' signatures. Should 0d wait for the researcher list (and T1), or ship the ask alone now with every finding still "Not from a known researcher"? I propose the ask alone first (R39-0d), the researcher list and verified findings as R39-0e once T1 lands.

## Order and cost
After 0c passes review. Nothing lands before T1 (Dinis's word); the keeper lands in the order I give. Cost: within the 0c and 0d figure in plan.md (6 to 12 USD with review fixes; not a firm quote).
