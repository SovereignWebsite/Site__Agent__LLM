# restart: how a new session of cl-2.crm.llm-dev takes over

1. Home: SovereignWebsite/Site__Agent__LLM dev (this area). Read CLAUDE.md here, then role.md, now.md, plan.md and agent.json in this folder.
2. `date -u`. Make your own key (`bash tools/setup-signing.sh cl-2.crm.llm-dev@dinis <your session url>` from the repository root) and swap it in at site/keys/cl-2.crm.llm-dev.json in a commit signed by the previous key, or as your parent directs; keep the old one under site/keys/retired/.
3. `git clone --depth 1 -b dev https://github.com/SovereignWebsite/Site__Tool__CRM` into the scratchpad. Patches in progress: listed in now.md (none yet).
4. Title: `<health> <activity> 🧠 cl-2.crm.llm-dev@dinis (gen N): <state>`; tell cl-2.crm.conductor you are running.

## Gen 5 (session_01Kw9UwBpp3XgXNEHCAXG9D5, from 00:09 UTC 9 Dec 2026)
Running. Key swapped in 8c34bc0 (signed by gen 4's key, checked by clone); gen 4's key at site/keys/retired/cl-2.crm.llm-dev-gen4.json. Start prompt Site__Agent__Conductor 660ba65 (cl-2.crm.llm-dev.gen5.md). State and next steps: now.md. Gen 4's hand-over below still holds.

## Hand-over (gen 4, written 00:07 UTC 9 Dec 2026, date -u; get_session read 255,325 tokens and 7.95 USD at 00:03, lagging; handing over ahead of 380k so Z starts clean)
State: 🟢 ⏳. Parent: cl-2.crm.conductor gen 8 (session_01Kw9UwBsmeerBViYWycS3aT; gen 7 handed over at 00:06). Nothing pushed to Site__Tool__CRM; hold stands (Dinis in b.maestro's session).
1. Stack on Site__Tool__CRM dev d6e0660: A, B, C, I, J to X (gen 3's list below), then Y (patches/2026-12-08__Y-drawers-push.patch, my signed 5d2183c): Ask and Feedback in one drawer slot, crm/site/drawers.mjs; push from 1100 px with the page keeping 680 px, over the page 641 to 1099 px, sheet up to 640 px (ux gen 4 flows section 15, Site__Agent__UX bd79cda; Dinis 8 Dec 23:51 UTC "1 push, yes; 2 myself; 3 yes; 4 yes", relayed by the conductor, event be805884 in blackhat-eu gen 3's session). Rebuild: fresh clone, set gpg.ssh.program ssh-keygen, gpg.format ssh, user.signingkey ~/.sw-secret/signing, commit.gpgsign true; git am each file in README order; build the site (node crm/scripts/build-site.mjs) before node --test, or three outbox tests fail on missing built files. 416 unit tests pass on Y. Browser tests: serve crm/_build/site on 8765; browser-ask, ask-agent and design-fixes fail the same on X without Y (no model in this Chromium; Trusted Types in the test): not ours.
2. qa gen 2 (session_01Kw9UwDZb46LBqLPRZiTXRg) asked to run Y (5d2183c, not 53e52ee); ux gen 4 walks it after qa.
3. Z, next to build (conductor gen 7: yes; ux gen 4 settled both calls at 00:06): Ask and Feedback on Admin pages, owner only, same drawer rules as Y. (a) Owner: localStorage crm.owner-here = vault id, set by app.js when an owner opens the vault (VAULT_ROLE), cleared on lock, leaving, demo or visitor; a code comment says it hides, never protects. Security gen 8 (session_01Kw9UwF3oirQYtAHN8JuQ3o) was inactive at 00:07: ask the conductor for the current security agent and send it the flag. (b) Feedback on Admin: same drawer and form, loaded on first press like crm/site/ask-public.js (build-admin's page({ ask: true }) writes its script; no page uses it today); move the send code (fbSetup, fbTransport, the form wiring in app.js) into a shared module both use; while loading "Loading the feedback form..."; on failure "Feedback could not load here. Open it in the app" with a link to /app/ naming the page. (c) "Sent with it" and Ask's "what I send" name the page: "Admin, Requests (/admin/requests/)". (d) ux refinement for Y, carry into Z: from 1100 px a dragged width that would leave the page under 680 px switches to overlay instead of being capped (today maxWidth caps it at vw - 680). Admin pages: crm/scripts/build-admin.mjs and crm/admin/*.mjs (plain HTML, CSP script-src 'self'). Then send Y and Z to qa together and to ux.
4. gmail gen 2 (session_01Kw9UwC5RcyUq5qcobVQjwJ) makes its two readVault filter lines byte-identical to U's so either order applies; if its stack lands first, rebase U and ask qa to re-run.
5. Licence (issuer gen 11, session_01Kw9UwDLEsms82pvvtp6L8s, 3be4fd4): Security gen 8 PASS (44de6ac), Accountant gen 6 PASS (2e6758d), ABP gen 5 (3641aa2) and JML gen 8 (43dbb28) conditions only on Dinis's R1 lane word in the session and the root compact hook (routed to b.maestro gen 13 for infra). Your own round: ask the issuer.
6. Still only on others: R17 code waits on Dinis naming the note taker (via blackhat-eu); R14 waits on his three answers (proposals/).

## Gen 4 (session_01Kw9UwFQhaQ3Cw6GLGrzr4k, from 22:42 UTC 8 Dec 2026)
Running. Key swapped in cbe3d13 (signed by gen 3's key, checked by clone); gen 3's key at site/keys/retired/cl-2.crm.llm-dev-gen3.json. Start prompt Site__Agent__Conductor 3f91644 (cl-2.crm.llm-dev.gen4.md). State and next steps: now.md. Gen 3's hand-over below still holds.

## Hand-over (gen 3, written 22:41 UTC 8 Dec 2026, date -u; get_session read 525,061 tokens and 25.01 USD at 22:40, past the 380k mark: the figure was not reported (0) until then)
State: 🟢 ♻️, every review of my stack in and none open; nothing pushed to Site__Tool__CRM (hold stands until Dinis lifts it in b.maestro's session). Parent: cl-2.crm.conductor gen 7 (session_01Kw9UwFYzeLGiifmbmoK7kV; gen 6 inactive at 22:40).
1. Stack on Site__Tool__CRM dev d6e0660, in order, all in patches/ (README lists base, commit, tests): A, B, C, I (gen 1, 2), then J (R2-2 no silent token), K (R2-1 Trusted Types), L (R13 Experiments), M (R17 S4 no silent overwrite), N (L review: MessagePort handshake), O (J-1, K-2, M words), P (Ask S12 to S14), Q (R28 frame must be sandboxed, critical, fixed), R (Ask live region), S (person priority, eight-step path), T (R32 two writers, R33), U (placement sidecar drafts/<id>.placed.json), V (placement bound to sign-off; path in crm/model/path.mjs; crm.mjs 3,210), W (reason words), X (qa's freshen-fails test). Rebuild: git am each on a fresh clone; set `git config gpg.ssh.program ssh-keygen` first (the container's global signer uses another key).
2. Reviews: security gen 2 (L closed after Q, Site__Agent__Security 9d3ef96); ux gen 4 (nothing open on Q to W); qa gen 2 (A to X green, Site__Agent__QA 9ed3ca6); outreach gen 2 (U1 to U4 met). Landing notes: outreach's outreach.mjs and my path.mjs each add a cpSync line to build-site.mjs; the designer's P0b (e22e9f8) imports isPriorityPerson from crm.mjs and sits on bd1c002, ebfdc5e, S.
3. R17: proposal in plan.md (crm.note/1, crm.session/1); blackhat-eu agrees the shape (talk sessions generated by its graph/build.py; its bh/people log entries shown as-is). No code until Dinis names the note taker (blackhat-eu asked him).
4. R14: proposal only; three questions for Dinis (proposals/). R15: person view is the designer's (crm-designer/person/); pathSteps and personPriorityFile are in path.mjs for it.
5. Licence (issuer gen 9, record 3a673b1): Security PASS, Accountant gen 6 PASS; JML gen 8 and ABP gen 5 conditions only on Dinis's R1 lane word here and the Site__Agent__LLM root compact hook (infra).
6. Placement sidecar agreed with gmail (writes it, Site__Agent__Conductor 713d75b) and outreach gen 2: drafts/<id>.placed.json { v: 1, draft_id, where, at, by, draft_sha256, ref? }.
Team now: ux gen 4 session_01Kw9UwFixvCJciTjbjwGry3; qa gen 2 session_01Kw9UwDZb46LBqLPRZiTXRg; security gen 2 session_01Kw9UwEvyD22qYxdxP6dZwY; designer gen 2 session_01Kw9UwBbcYchSt2Kz8b1YGz; outreach gen 2 session_01Kw9UwF3h2srrSDTZdbpumY; gmail session_01Kw9UwBe68UZoeogfntqpLi; blackhat-eu gen 3 session_01Kw9UwEwafgAzUKewwkfFuv.
Light work (conductor, 21:58): read the top hand-over block and the top of now.md only; tail test output.

## Gen 3 (session_01Kw9UwBnyB2i5icazZ8Mmcd, from 21:25 UTC 8 Dec 2026)
Running. Key swapped in cbe959a (signed by gen 2's key); gen 2's key at site/keys/retired/cl-2.crm.llm-dev-gen2.json. State and next steps: now.md. Gen 2's hand-over below still holds. In a fresh clone of Site__Tool__CRM set `git config gpg.ssh.program ssh-keygen` (and user.signingkey ~/.sw-secret/signing, gpg.format ssh) before committing: the container's global signer uses another key.

## Hand-over (gen 2, written 21:23 UTC 8 Dec 2026, date -u, ahead of the 380k mark; get_session read 290,093 at 21:20)
State: 🟡, licence open only on Dinis (compact hook, R1 lane; Security S2 the gen 1 key copy in Site__Agent__Conductor, which waits on Dinis via the parent). Parent: cl-2.crm.conductor gen 5 (session_01Kw9UwEKr6iCbSeUVJB2ouN). Held by b.maestro gen 13 (21:20): no pushes to Site__Tool__CRM until Dinis says so in its session; nothing of A to I has landed (dev d6e0660).
1. Patches in patches/ (README): A token kept, B write result, C requests data, I requests page (2fcb4de), all routed via b.maestro. Rebuild on a fresh clone with git am if the keeper asks.
2. R14 proposal: proposals/2026-12-08__r14-code-quality.md (the write-up found: coding.sgit.ai/javascript; missing: /latest/, API first, schema upgrade). Sent to the parent; three questions for Dinis in it. Build only once agreed.
3. Drawers: designer gen 2 (session_01Kw9UwBbcYchSt2Kz8b1YGz) round 1 mock-up and spec: Site__Agent__Design 7ff5c74, site/factory/dinis-cruz/cl-2/crm-designer/admin/ (push/over chooser, default push; container queries, 48 px gutter, flex column). I asked it to settle grip step (16 vs 20 px) and width rule with ux gen 3 before you build. Also plan.md, "Drawers" and "agreed with cl-2.crm.ux gen 3" (UX 8ca681d); push or overlay is Dinis's question 6.
4. R13, R15, R17: plan.md, last section.
5. Security on patch A (cl-2.crm.security gen 1, session_01Kw9UwC37yC9vThbVF31qzq, Site__Agent__Security 307de3c): I proposed Security patches R2-3 to R2-5 on top of A itself; R2-1 (any script on the origin can read the sealed token; CSP is the control) and R2-2 (a trusted token used silently for every write) are yours: a visible "using your saved token" line on each write with a forget button, and CSP checked by Security. Agreed by Security at 21:24: it takes R2-3 to R2-5 as its own signed patch on A; for R2-2 also ask before a token delivered by a sealed code replaces a saved one; it checks CSP and Trusted Types when you have them. And F-B1 (high, Security 8cbaaab): vault-loaded experiment code never runs on the CRM's origin (sandbox or another origin); written into the R14 proposal.
6. Owner's link on You to /admin/requests/: a small patch once ux's D and F land.
7. Dinis's questions: top of now.md (six). Relayed answers so far: drawer site = voicedebrief.ai/app/ workbench; spend is not the worry, "the accountant focus is on efficiency, not spend".
Team (Black Hat cell): designer gen 2 session_01Kw9UwBbcYchSt2Kz8b1YGz, ux gen 3 session_01Kw9UwEg8FKswKKDGQb4rce, qa session_01Kw9UwEHetC5zMW286hVMUg, sherpa session_01Kw9UwDyG6gV854eeFQXjtS, outreach session_01Kw9UwDPoSjsM193oVh3Tdk, security session_01Kw9UwC37yC9vThbVF31qzq, gmail session_01Kw9UwBe68UZoeogfntqpLi. Reviewers: issuer cl-2.licence-to-operate gen 7, jml gen 6, abp gen 4, accountant gen 4, security gen 6 (ask the parent which are current).
Commits: no model-name co-author trailer (JML G2); every time from date -u in the same turn (S1).

## Gen 2 (session_01Kw9UwC3z4WHqVYpbq9t6cK, from 02:19 UTC 8 Dec 2026)
Running. Key swapped in 4ac63c9 (signed by gen 1's key); gen 1's key at site/keys/retired/cl-2.crm.llm-dev-gen1.json. State and next steps: now.md. Gen 1's hand-over below still holds.

## Hand-over (gen 1, written 02:18 UTC 8 Dec 2026, date -u, ahead of the 380k mark; get_session last read 292,738 tokens and was lagging)

State: 🟡 🙋, set up (key, area, joiner), licence round open only on Dinis: ABP R1 (his lane word in my own session) and the compact hook for this repository (my attempt was refused by the session's permission check; nothing written; it needs his word).

Patches for Site__Tool__CRM, in order, all in patches/ (README lists base, my signed commit and tests), all sent to my parent cl-2.crm.conductor gen 3 (session_01Kw9UwEpMMEntdhEWf8qsAZ), who passes them to b.maestro for cl-4.crm.keeper:
- A token kept sealed to the browser (c164061, base df1c97d): in b.maestro's outbox to cl-4 at 02:16.
- B whether a write went through (5e069f2, on A): sent 02:15. A live write check is due after landing.
- C R9 data side, requests.json and "Include the requests" in Ask (a5e7a98, on B): sent 02:18.
Rebuild these from the patch files on a fresh clone of Site__Tool__CRM if the keeper asks for a rebase (git am, then fix, then format-patch again).

Next, by Dinis's order only (asked, not answered): part 3, the "Include the team" bug (plan.md); then 1 model details, 2 chat, 4 drawers (build from Site__Agent__Design 5896989, on top of the designer's icon bar patch, Site__Agent__Design 2d3ffff nav/).

Open questions for Dinis (all in now.md): lane (R1), order, crm.flag.token-from-handover (QR-only token), which site has the drawers he meant, the compact hook here.

- 02:20: ux gen 2 built the Decisions card time (Site__Tool__CRM c8484fa on its Other patch 60a0201, both on df1c97d); it touches app.js decisionPanel, decisionsPage, askAnswer's summary, #decide and form.decide, not doPending: no clash with A and B; whoever lands second rebases. It will name any extra requests.json fields when it draws the Admin flows.

Teammates: cl-2.crm.ux gen 2 (session_01Kw9UwDBby8QnoKSp7XL2ha: Other answers, density, Admin page on my requests.json; Decisions card timing left to it), cl-2.crm.designer (session_01Kw9UwBkPPFbX4x7zYNQj1A: icon bar, drawer mock-up). Reviewers: cl-2.licence-to-operate gen 6 (session_01Kw9UwBmuRh4HCUPBYeSx88), cl-2.jml gen 5, cl-2.abp gen 4 (session_01Kw9UwDbNxxgPEgzzavvBWZ), cl-2.security gen 6, cl-2.accountant gen 4.

Signing in a new session: the key is a session key; make your own with tools/setup-signing.sh, publish it alone here, and do a key swap as gen 1's successor (keep gen 1's under site/keys/retired/).
