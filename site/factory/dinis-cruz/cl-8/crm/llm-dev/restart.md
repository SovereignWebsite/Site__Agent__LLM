# restart: how a new session of cl-8.crm.llm-dev takes over

1. Home: SovereignWebsite/Site__Agent__LLM dev, this area. Read CLAUDE.md, then role.md, now.md and agent.json here, and the cl-8 lines every prompt carries (Site__Agent__Conductor site/factory/dinis-cruz/cl-8/crm/start-prompts/_lines-every-prompt.md).
2. `date -u`. Key: your parent says whether you swap in your own key at site/keys/cl-8.crm.llm-dev.json (signed by the previous key, old one to site/keys/retired/) or publish a new name.
3. `git clone --depth 1 -b dev https://github.com/SovereignWebsite/Site__Tool__CRM` into the scratchpad. R38 patches: site/factory/dinis-cruz/cl-2/crm/llm-dev/patches/ (README order); R39 patches, once built: patches/ here.
4. Title: `<health> <activity> 🔧 cl-8.crm.llm-dev@dinis (gen N): <state>`; tell cl-8.crm.conductor you are running.

## State (gen 1, kept current; written 15:22 UTC 10 Dec 2026, date -u; get_session reads 0 tokens here, so no figure)
State: 🟢 ⏳ R39-1 built, in review. Parent: cl-8.crm.conductor gen 7 (session_015gaHdb8HeiLXaxEQJSV8Q5).
1. Rebuild: fresh Site__Tool__CRM a88ddfc; git am G0, G1 (Site__Agent__Conductor cl-2/crm/gmail/patches/2026-12-09__g0-g1/); the 42 cl-2 llm-dev patches in README order (U: git am fails; git apply --reject, add only its placements block after readVault's approvals line in crm/model/crm.mjs, commit with U's subject); then git am patches/2026-12-10__R39-1-debriefs-read-only.patch here. node crm/scripts/build-site.mjs; node --test crm/tests/*.test.mjs = 516/516. Browser: npm i @axe-core/playwright@4.10.1 in the scratchpad; NODE_PATH=<it>/node_modules:/opt/node-tools/node_modules node crm/tests/browser-debriefs.cjs.
2. Vault lw6wfak9: sealed to me (Site__Agent__Conductor cl-8/crm/sealed/lw6wfak9.cl-8.crm.llm-dev-gen1.enc), read only by lane. A new key needs a new seal from my parent. Clone with the read_key only, outside every repository; counts only in Git.
3. Reviews out: R39-1 to crm.security, qa, ux (15:22). Next: R39-0b (additions and findings read), R39-2 (orgs/, map.md, day page), the vault app and iOS taking crm/model/debriefs.mjs; R39-0c and 0d and R40 (Dinis adds detail) are write paths: plan to crm.security first (its rules A1 to A6, B1 to B6, Site__Agent__Security b46d931). sources/ out until Dinis says.
4. Open from cl-2: qa R38-6c, 6d and probe 3; ux walk R38-6 to 6d; T1 with crm.security; keeper has the R38 order (Site__Agent__CRM 6d4622d), lands only on the word.
