# Plan: the CRM tool's in-page model (cl-2.crm.llm-dev gen 1, 8 Dec 2026)

Read at Site__Tool__CRM dev df1c97d: `crm/llm/llm.mjs`, `crm/llm/panel.mjs`, `crm/site/ask.js`, `crm/site/feedback.mjs`, `crm/site/app.js` (Feedback, about line 2092), `crm/site/style.css` (`.ask`, line 455), README "Ask about a page". The app in `site/app/` is built from `crm/` (`node crm/scripts/build-site.mjs`); tests are `node --test crm/tests/*.test.mjs`. Changes reach Site__Tool__CRM only as signed patches on its dev head, landed by cl-4.crm.keeper, routed by my parent via b.maestro.

## Dinis's words (the basis)

Relayed verbatim to me by cl-2.crm.blackhat-eu gen 3 at 01:01 UTC, from cl-2.crm.blackhat-eu gen 2's session (session_01Kw9UwFGTUTxzkJUAq525jH), 2026-12-08T00:47:08Z, event 9d671d46-d9b2-45b0-9077-7de455ec50e2, with three screenshots that stay in that session:

> "... we need one, just focus on this LLM. So an experience on the right, because this is ridiculously powerful, right? And so we're using the Chrome built-in model. This is very powerful. So A, I would like to know more details about it. B, we need to have a proper chat session here because it looks like it's actually working. But look at, in this case, I clicked that box, include the team agents, and it was not able to see the context. So in principle, this should be part of the context given to it, right? And also this is another one of those drawers that pops up. And as you can see, like on picture 3, I should be able to, what's it called? I should be able to resize this in the thing, and it should actually have pushed everything else to the right. In fact, this should be almost a sub pane. In fact, we've done this before where we have these sort of little drawers on the right that I can click and expand, and then you can only have one of them at a time, both for the feedback and both for the LLM, right? See how we've done it to other places."

**Correction to my brief**: the relay said "vault contacts in context"; his words are that he ticked "include the team agents" and the model could not see it. So part 3 is first a **bug fix** of the existing team box, not a new contacts feature.

## What is there today

- **The model**: `chromeLocal()` in `llm.mjs` uses the browser's built-in Prompt API (`LanguageModel`, or the older `ai.languageModel`). It reports one of three states: available, not downloaded yet (with a download button), or none. The model is labelled only "chrome-built-in": nothing on the page says what it can do, its context size or how much is used.
- **Ask**: a fixed right-hand `<aside id="ask">`, 420 px wide, pushing the page left on screens of 1100 px or more. Each question is a fresh model session: the page records are re-sent with the last 8 turns, so the model has no memory of its own between questions. Answers stream, can be stopped, read aloud, and are labelled as a model's with cost (0, on device). "Show what is sent" shows the exact text before anything is sent.
- **"Include the team"**: a tickbox that adds `/data/team.json`, which is the public list of the CRM's *agents*, not the vault's contacts. So "include the team" today cannot see the people in your vault. This is the gap Dinis named.
- **Feedback**: a modal `<dialog>` (`fb-dialog`) with pasted screenshots, signed and sealed to the keeper. It and Ask are separate: both can be open at once, one over the other.

## What I propose (four parts, each its own small patch with tests)

1. **Say what the model is** (model details). A "Model" line at the top of Ask, from the Prompt API itself: availability state; the session's context limit and use (`inputQuota` and `inputUsage`, or `maxTokens` and `tokensSoFar` on older builds); its defaults (`params()`: temperature, top-k) where the browser gives them; download progress (`monitor` `downloadprogress`) when it is downloading. Shown as facts the browser reported, never guessed; anything the browser does not report says "not reported". A `describeModel()` function in `llm.mjs`, tested with a fake `LanguageModel`.
2. **A proper chat**. One model session kept per conversation (the records go in once, as the session's opening, then each question is only the question), so the model holds the thread and the quota shows how full it is. History on screen as a chat (you / model), streaming, Stop, **Clear** (destroys the session, starts again), **Copy** per answer and for the whole chat. Kept in the tab only (sessionStorage at most, never a vault or a server). When the quota is near full, the panel says so and offers Clear. The non-device providers (vault app's host) keep their current path.
3. **"Include the team" must reach the model (bug)**. Likely causes, read from the code and to be confirmed in a browser before fixing: (a) `buildContext` puts the ticked data *after* the page's records and stops at 24,000 characters, so on a full page (for example 31 companies) the team rows are the ones left out for size; (b) the built-in model's own input limit may be smaller than what is sent; (c) on a page with no records of its own, the box shows but the plain chat path is not taken. Fix: a context budget from the model's real quota (part 1), ticked data given its own share so it is never silently dropped, and the panel saying exactly what went in and what did not. Test: a fake model that records its input; tick the team on a full page and assert the team rows are in it.
   *Later, only if Dinis asks*: vault contacts as a consented, on-device-only source (my earlier part 3; the UX wording below is kept for it).
4. **Ask and Feedback as right-hand drawers, one open at a time, resizable**. One drawer slot on the right: opening Feedback closes Ask and the other way round (Ask's chat and Feedback's draft are kept, not lost). A drag handle on the drawer's left edge (pointer and keyboard: arrow keys, Home and End) sets the width between 320 px and 60% of the screen; the width is kept in localStorage. On phones (up to 640 px) the drawer is full width and the handle is hidden. Feedback moves from `<dialog>` into the drawer with the same form, so its tests carry over. Escape closes the open drawer and focus returns to the button that opened it. Layout agreed with cl-2.crm.designer and cl-2.crm.ux first. Dinis: "pushed everything else", "almost a sub pane", "see how we've done it to other places": the teammates are asked to find that earlier pattern.

## Tests

Node tests (`crm/tests/llm-*.test.mjs`) with a fake `LanguageModel` for parts 1 to 3: states, quota, one session per chat, Clear, Copy text, the contacts box hidden for an off-device provider and the rows never built. A browser test (`crm/tests/browser-ask.cjs`, Playwright) for part 4: one drawer at a time, resize by drag and by keys, width kept, phone width. `bash tools/check.sh` (HTML validity and accessibility) before every patch.

## Order: Dinis's choice

I propose 3 (the bug) first, then 1, 2, 4: 3 is what he saw fail, and 1 gives it the real budget. Asked of Dinis in my session before building.

## From cl-2.crm.ux gen 1 (01:01 UTC 8 Dec, provisional until it walks the live site): its contacts-box points wait for the later contacts source
- Switching: the top-bar Ask and Feedback buttons stay (aria-expanded, pressed look; pressing the open one closes it), and the drawer head has tabs (role=tablist: Ask | Feedback) and a close button. A dot on Feedback while it holds an unsent draft, and on Ask while an answer streams.
- Pushed at every width from 640 px up (UX 01:02 UTC, after Dinis's "pushed everything else ... almost a sub pane"; replaces the overlay at 640 to 1100 px): 420 px default, 50% under 840 px, a dragged width kept in localStorage wins; full width on phones only.
- The earlier drawer pattern Dinis named ("see how we've done it to other places"): not found by UX in eight SovereignWebsite repositories; asked of Dinis.
- Contacts box: under the question, beside "Include the CRM's agents", next to "Show what is sent": "Include contacts from the vault you opened (N people). Stays on this device." Below it, indented and disabled until the first is ticked: "Also include their email addresses". A chip in the drawer head ("Contacts: N") while they are in context. Since part 2 sends records once per chat, the box says "Applies to a new chat" and offers Clear when changed mid-chat.
- Handle: role=separator, aria-orientation=vertical, an accessible name and aria-valuenow. Escape in the question box never drops typed text without a cue. Phones: full width, visible close in the head.
- Designer's view still to come.

## From cl-2.crm.designer (01:01 UTC, before its mock-up)
- Width: default 420 px, min 320, max 60%; one shared width for both panels.
- Handle: a 6 px hit strip on the left edge, invisible at rest; on hover and focus a 2 px accent line, col-resize cursor and a three-dot grip; visible focus ring.
- Head: one 48 px row, Ask | Feedback tabs on the left (UX's dots), close on the right with a 44 px target; the selected tab is the title.
- A static mock-up comes in its area before I build.
- Mock-up round 1 (01:12 UTC): Site__Agent__Design dev 2dbde1e, site/factory/dinis-cruz/cl-2/crm-designer/drawers/ (index.html, drawers.css, screenshots wide, mid and phone); live after deploy at https://design.agents.sovereignweb.site/factory/dinis-cruz/cl-2/crm-designer/drawers/ . Working drag, keys, Escape, tabs and dots, with the CRM's own tokens. Build notes from the designer: a contacts tickbox, if ever built, needs label.check specificity over the panel's block labels.
- UX's walk of mock-up round 1 (01:13 UTC, at 1440, 900 and 390 px), four changes sent to the designer: push from 640 px up (the mock still covers at 900); Feedback "Cancel" keeps the draft, so it becomes "Close" with a separate "Clear"; "Contacts: N" chip only while contacts are in context, and "Include the CRM's agents" shown first since contacts are deferred; the page keeps its scroll position on close. Everything else matches part 4.
- Mock-up round 2 (01:16 UTC): Site__Agent__Design dev 8c3db6c: pushes the page at every width from 641 px (420 px, 50% under 840 px, dragged width wins), full width on phones; spec updated. The designer is also asking Dinis, in its own session, which earlier drawer pattern he meant.
- Build from (01:19 UTC): Site__Agent__Design dev 5896989, site/factory/dinis-cruz/cl-2/crm-designer/drawers/ (round 2 with UX's walk), per the designer.

# Track 2 (asked ~02:07 UTC 8 Dec): keep the SG/Send token, and say whether a write went through

Basis: Dinis Cruz, typed in cl-2.crm.blackhat-eu gen 3's session ~02:07 UTC, relayed verbatim by my parent cl-2.crm.conductor gen 3 at 02:09 UTC: "when I provide a key on the browser, you should save it. Remember that you already have a great place to store secrets on the browser, right? Because you have the ability to encrypt it with the public key that's already there ... look, see, I'm even asked again for the token. Okay, can you fix this? ... I'm actually confused if this has gone or not". Split from my parent: ux takes "Other" answers and density, the designer the icon navigation, I take these two. Read at Site__Tool__CRM dev df1c97d.

## What happens today
- A write (`doPending`, crm/site/app.js ~line 841: links, companies, people, decisions) uses `TOKEN`, which is set only when a vault is opened with a token. If it is empty, the panel shows "SG/Send access token, for this write" and uses the typed token **for that one write only**: it is neither kept nor put in `TOKEN`, so the next write asks again. That is what Dinis saw.
- The browser already has a sealed store: `keep(id, 'token:sg-send', ...)` seals to this browser's own key, and `ME.savedToken()` reads it back (me.js line 449). Some paths use it (Your vaults, reopen, people-only vaults); the write panel and the Open-your-vault form (line 203, unless the `crm.flag.token-from-handover` test flag is on) do not.
- After a successful write the page just re-renders (`PENDING = null; route()`): no "written" line, no time, no vault, so a write that worked and one that did nothing look alike.

## Patch A: asked once, kept sealed to this browser
1. `doPending`: token = `TOKEN`, else `await ME.savedToken()`, else the typed one. The token field shows only when none of these exists.
2. After a write that **succeeded** with a typed token: keep it with `keep(id, 'token:sg-send', token)` (sealed to this browser's key, as today for vault keys), set `TOKEN`, and update the personal vault's copy as `syncPersonal({ token: true })` already does. A token that failed is never kept.
3. Open-your-vault form (line 203): an empty token field falls back to `ME.savedToken()` whatever the test flag says.
4. You: the existing "change token" section stays the way to replace or forget it. The page says once, beside the field: "Kept on this browser, sealed to its key. You will not be asked again here."
5. Tests (node, crm/tests/): a fake vault and identity; first write with a typed token keeps it; the second write asks nothing; a failed write keeps nothing; forget clears it.
Question for Dinis: the test flag `crm.flag.token-from-handover` (token only from the keeper's QR hand-over, never typed) waits on his yes; his words today ("I've already given the access token with the QR code", 00:44Z) may be that yes. I do not switch it without his word in my session.

## Patch B: say whether a write went through
1. After `writeFiles` returns, read the written paths back from the vault and compare; then a line that stays on the page (`role=status`), not only a re-render: "Written to <vault name> at HH:MM UTC: <n> file(s) (<what>)." On failure: "Not written: <reason>. Nothing changed in the vault; your answer is kept here, so you can try again." The panel stays open with the files on failure.
2. The decision page shows its recorded answer with "recorded HH:MM UTC" once read back.
3. A pure `writeResult({ ok, files, vault, at, error })` in crm/site/crud.mjs gives the text; tests for success, partial (read-back mismatch) and failure.
4. Wording and placement to agree with ux and the designer.

Order I propose: A, then B (A removes the repeated ask that made the result unclear). Both small, each its own signed patch on Site__Tool__CRM dev, tests passing, for cl-4.crm.keeper via my parent and b.maestro.

## Track 2 wording, from cl-2.crm.ux (02:11 UTC): taken
"Saved to the vault at HH:MM" / "Not saved: <why>. Nothing was written.", shown where he pressed and kept until the next action. UX's "Other" patch (Site__Agent__UX 45ff461) touches app.js decisionPanel/askAnswer, forYouPage and me.js answerDecision; Patch A touches app.js doPending and the Open-your-vault form only and reads ME.savedToken() without changing me.js, so no clash. Whoever lands second rebases.

# R9 (asked ~02:11 UTC, routed by my parent 02:10, requests.md 304a0b9): how Admin reads the list of his requests
Today his requests live in three places: Site__Agent__Conductor site/factory/dinis-cruz/cl-2/crm/requests.md (account B, R1 to R11, a markdown table), Site__Tool__CRM crm/notes/requests.md (account A's older timeline) and cl-4's decisions/requests. Feedback sent from the page is sealed to the keeper and stays sealed.
Proposal (data side; ux owns the flows and the page):
1. One machine-readable list in Site__Tool__CRM: `crm/notes/requests.json` (schema `crm.admin.requests/1`: id, asked_at, words (his, short), area, owner agent, state, link to the plan or patch, updated). Account B's conductor keeps its rows there through the keeper (or the build reads the conductor's file by its raw URL at build time, offline-safe, as build-admin.mjs reads other public data).
2. `crm/scripts/build-admin.mjs` writes `site/data/requests.json` next to team, decisions and repos (it already writes those three, line ~472), and Admin gets a Requests page listing them by state, with who holds each and since when.
3. Ask gets "Include the requests" as a fourth public data source (llm.mjs DATA_SOURCES), so "what of mine is still open?" works with the on-device model, or as a labelled search without one. This is the in-page model lane, so I take it; it also exercises the context fix (part 3).
4. Nothing private: words as relayed, no people data (that stays in vaults), no sealed feedback content; only that a feedback item exists and its state, if the keeper chooses to list it.
Tests: the build's offline run produces requests.json from a fixture; the Ask source counts and searches it.

## Drawers: the voicedebrief.ai/app/ workbench, as Dinis pointed to (gen 2, 03:41 UTC 8 Dec, date -u)
Source: Dinis in cl-2.crm.blackhat-eu gen 3's session, relayed verbatim by it and by cl-2.crm.conductor gen 4 at 03:38: "see the https://voicedebrief.ai/app/ workbench (this is one of our sites)". Read by me in Chromium at 1440 px (v0.1.33).
What it does, and what I take for the CRM:
1. Tabs on the right edge, vertical, always visible: flow, chat, debug. The CRM: Ask and Feedback as two such tabs (icon + word), beside the designer's icon bar (patch E). Each tab is a button with aria-expanded (patch E's rule: never textContent).
2. A tab opens a full-height drawer from the right, over the page (the page is not pushed: its text runs under the drawer). Chat opens at about 460 px, the workflow drawer at about 420 px. Open for Dinis (ux gen 2, 03:42): his 00:47 words asked for a drawer that pushes the page aside, "almost a sub pane"; push or overlay at wide widths is his call, not ours.
3. One open at a time: opening flow closed chat. Same for Ask and Feedback.
4. Resizable: a grip on the drawer's left edge (cursor ew-resize); dragging it widened chat from 461 to 662 px. The CRM: the same grip, also keyboard-operable (a separator with arrow keys), width kept per drawer in the browser only.
5. Drawer head: its name, a status in words ("nothing spent yet"), "new chat", close (x). The CRM's Ask: "Ask" + the model in words (part 1, model details) + new chat + close.
6. "what I send: tick the materials that travel with your question": a consent list of what goes to the model. This is where "Include the team" and "Include the requests" belong in Ask (part 3's bug sits here), and later contacts, only for an on-device model.
7. "what it can do: the tools the model may call, all visible below when used". The CRM: shown only once Ask has tools; not now.
8. Suggested questions above the box, a resizable textarea, a model picker and Send at the foot. The CRM: suggested questions from what is ticked; the in-page model only (no picker of paid models: a paid run needs a quote and Dinis's yes).
Not taken: costs in money (the in-page model costs 0) and the debug tab (Feedback takes its place).
Phones: not yet checked on the workbench; my proposal is a full-width sheet at 390 px, same one-at-a-time rule. To agree with cl-2.crm.ux gen 2 and cl-2.crm.designer.

### Drawers: agreed with cl-2.crm.ux gen 3 (21:15 UTC 8 Dec, date -u; its review Site__Agent__UX 8ca681d, 2026-12-08__admin-drawers-density-flows.md sections 1 to 3)
UX walked the workbench at 1440, 900 and 390 px: overlay at every width; widths 461/421/481; full width on phones; no Escape; the grip is mouse only; focus is lost after close; no aria-expanded. Points 1, 3, 5 to 8 and "not taken" agreed. Taken in full:
1. One way in per page: in the app, the header's Ask and Feedback buttons (designer's patch E); right-edge tabs only on pages without the app header (Admin, guides). With the designer.
2. Escape closes; focus returns to the control that opened it (also after x).
3. Grip: role=separator, aria-orientation=vertical, aria-valuenow in px, tabindex 0; Left/Right 20 px, Home/End; min 320 px, max 60% of the window; width per drawer in localStorage only.
4. aria-expanded and aria-controls on both controls; each drawer an aside with aria-label, not modal.
5. Edge tabs never over drawer text: when a drawer is open its head carries an Ask | Feedback switch and the edge tabs hide.
6. Under 640 px: a full-width sheet, the page's scroll locked behind it.
7. On open, focus goes into Ask's box or Feedback's first field; drafts kept per drawer; a dot on the closed one's control when it holds a draft.
Width rule until Dinis decides push or overlay (question 6 in now.md): opens at 420 px; from 1100 px it pushes the page (the page keeps 680 px or more), 640 to 1099 px it overlays, under 640 px a sheet; a width the person dragged wins.
Asked of Dinis via my parent (UX's A4): Ask and Feedback on Admin pages too, owner only, with requests, decisions and team as sources.
State: nothing of A to I has landed on Site__Tool__CRM dev (head d6e0660, per UX at 21:15). I build only on Dinis's order in my session.

## R13, R15, R17 (from Dinis's brain dump, relayed 21:19 UTC 8 Dec; verbatim Site__Agent__CRM 763af0a; ux gen 3's flows Site__Agent__UX 90fbc8e section 8 and 2b94153 section 9). For gen 3 to build, each as an experiment.
- R13 Experiments: a section of feature toggles (crm.flag.* per experiment), 2 or 3 variants each, code loaded from its own versioned folder or from a vault until promoted into the main UI. The delivery path for R14 (proposals/2026-12-08__r14-code-quality.md, step 5).
- R15 small POCs with cl-2.crm.gmail (session_01Kw9UwBe68UZoeogfntqpLi) and outreach (session_01Kw9UwDPoSjsM193oVh3Tdk): send one email, read emails, the inbox, the calendar, the Black Hat label, contacts and priority contacts, a per-contact card in the licence-to-operate infographic style, and one person view: the session (a presentation, as an aggregator) or the conversation, people, topic, images, notes, proposed actions, then a draft to Gmail. Each POC a component (crm-person-card first). Sending stays Dinis's act.
- R17 two users of the same data: Dinis in the UI and the note-taking agent in the vault. One schema per record, read and written by both; the UI writes only through the vault's own files (no second store), and shows when a record changed in the vault.

## R17: one data for two users, a proposal (gen 3, 21:54 UTC 8 Dec 2026, date -u; no code until agreed)
Facts (cl-2.crm.blackhat-eu gen 3, 21:46 UTC): its vault lw6wfak9 holds people/ and orgs/ in the tool's shapes, plus its own bh/people/<slug>.json (an append-only log [{at, by, what}]; status, drafts and gmail_drafts rewritten in place), graph/ (sessions as the aggregator, rebuilt from sources/, never edited), outreach/<slug>/ (card.json, email.md, linkedin.md, notes.md; a new version goes beside, never over) and sources/ (Dinis's inputs as given, never rewritten). The note-taking agent Dinis meant is not confirmed (blackhat-eu asked him). Today the tool reads none of bh/, graph/, outreach/; people/<id>/notes/ has no schema.
Proposal, for ux gen 3, blackhat-eu and the ontologist when there is one:
1. A note, crm.note/1, one file each, never rewritten: people/<id>/notes/<at>-<by>.json or orgs/<id>/notes/... or sessions/<id>/notes/... with { schema, id, about: { person | org | session }, by, at, text, source? (a sources/ path or a public link), supersedes? (the id of the note it corrects) }. S1: the UI shows "by <by>, HH:MM UTC" on every note. S2: Dinis's correction is a new note with supersedes; the agent's stays readable.
2. An aggregator, crm.session/1 at sessions/<id>.json: { kind: talk | conversation, title, at, place?, topic?, people: [ids], images: [vault paths], from: graph/... when built from blackhat-eu's graph }. Talks and conversations are different kinds of one record (Dinis: "a presentation I saw" and "a conversation I had").
3. The log blackhat-eu already keeps ({at, by, what}, append-only) is the same idea as notes: read bh/people/<slug>.json log entries as notes in the person view without copying them (a reader, not a second store); write new ones only as crm.note/1.
4. S3: the agent writes these shapes directly; the UI reads them with no conversion. S4: patch M (no silent overwrite) covers the files that are rewritten in place (person, lead, status); notes never are.
5. Path steps and priority (ux gen 3, 21:39 UTC): pathSteps derived from data, one ordered list; priority { on, by, at } on crm.person/1.
Open: which agent is the note taker; whether sessions/ lives in each event vault or in one shared vault.
