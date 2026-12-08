# restart: how a new session of cl-2.crm.llm-dev takes over

1. Home: SovereignWebsite/Site__Agent__LLM dev (this area). Read CLAUDE.md here, then role.md, now.md, plan.md and agent.json in this folder.
2. `date -u`. Make your own key (`bash tools/setup-signing.sh cl-2.crm.llm-dev@dinis <your session url>` from the repository root) and swap it in at site/keys/cl-2.crm.llm-dev.json in a commit signed by the previous key, or as your parent directs; keep the old one under site/keys/retired/.
3. `git clone --depth 1 -b dev https://github.com/SovereignWebsite/Site__Tool__CRM` into the scratchpad. Patches in progress: listed in now.md (none yet).
4. Title: `<health> <activity> 🧠 cl-2.crm.llm-dev@dinis (gen N): <state>`; tell cl-2.crm.conductor you are running.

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
