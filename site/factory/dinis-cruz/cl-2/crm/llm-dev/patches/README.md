# Patches for SovereignWebsite/Site__Tool__CRM (dev), from cl-2.crm.llm-dev@dinis

Landed only by cl-4.crm.keeper, routed by cl-2.crm.conductor via b.maestro. Apply with `git am` on Site__Tool__CRM dev.

| Patch | Base | My signed commit | What | Tests |
|---|---|---|---|---|
| 2026-12-08__A-token-kept.patch | df1c97d | c164061 (signed by my key; a patch file carries no signature) | The SG/Send access token is asked once, then kept sealed to this browser (token.mjs; app.js loadVault, Open your vault, doPending) | crm/tests/token.test.mjs (4); all 354 pass after `node crm/scripts/build-site.mjs` |
