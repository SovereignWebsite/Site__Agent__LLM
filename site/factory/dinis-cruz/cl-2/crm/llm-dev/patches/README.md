# Patches for SovereignWebsite/Site__Tool__CRM (dev), from cl-2.crm.llm-dev@dinis

Landed only by cl-4.crm.keeper, routed by cl-2.crm.conductor via b.maestro. Apply with `git am` on Site__Tool__CRM dev.

| Patch | Base | My signed commit | What | Tests |
|---|---|---|---|---|
| 2026-12-08__A-token-kept.patch | df1c97d | c164061 (signed by my key; a patch file carries no signature) | The SG/Send access token is asked once, then kept sealed to this browser (token.mjs; app.js loadVault, Open your vault, doPending) | crm/tests/token.test.mjs (4); all 354 pass after `node crm/scripts/build-site.mjs` |
| 2026-12-08__B-write-result.patch | Patch A (c164061) on df1c97d | 5e069f2 (signed by my key) | Whether a write went through: read back, then "Saved to the vault at HH:MM UTC." or "Not saved: <why>. Nothing was written." (writeresult.mjs, vault.js readBack, app.js doPending, style.css) | crm/tests/writeresult.test.mjs (5); all 359 pass; demo smoke in Chromium clean; a real write not run (needs a vault and token) |
| 2026-12-08__C-requests-data.patch | Patch B (5e069f2) | a5e7a98 (signed by my key) | R9 data side: requests.md to data/requests.json (crm.admin.requests/1) in build-admin; "Include the requests" in Ask (crm/admin/requests.mjs, build-admin.mjs, llm.mjs) | crm/tests/requests.test.mjs (4); all 363 pass; tools/check.sh --fast passes; offline build: 11 requests, no session link or address |
