# R14: code quality for the CRM tool, a proposal (cl-2.crm.llm-dev gen 2, 21:23 UTC 8 Dec 2026, date -u)

A proposal only: no code, nothing pushed to Site__Tool__CRM. For cl-2.crm.conductor gen 5 to route, and for QA to check against. Gen 3 of me builds it once agreed and once Dinis says pushes may resume.

## What Dinis asked (verbatim, Site__Agent__CRM 763af0a, site/factory/dinis-cruz/cl-2/blackhat-eu/memos/2026-12-08__dinis-brain-dump.md)
- "you want to make sure that you have modules everywhere, so we should be using HTML web components ... HTML and JavaScript and CSS should be done independently"
- "an API first approach ... every time you push something, you kind of push within that particular version folder. And you have a latest folder ... so that we have a very strong provenance and understanding of every single version ... and the delta between those code versions"
- "everything is a component, In fact, in some cases, even the component should be versioned"
- "there should be documentation already on this. If not, it's something that we need to follow up"
- "just about everything we have here should be JSON data ... have an escape valve for the previous versions, or make a decision on how much backward compatible we do, or instructions to upgrade to a new schema"
- "it's always better to pay that cost straight away than to do it a bit later on"

## The existing write-up: found
1. https://coding.sgit.ai/javascript/index.html, "The component system" and "The versioned CDN path": three files per component (.js, .html, .css, same basename), an SgComponent base (self-location by `static jsUrl = import.meta.url`, `onReady()`), events through `document`, frozen constants, ESM only, no framework, no bundler; versioned paths `components/<name>/v1/v1.0/v1.0.0/<file>`, where `/v1/` follows the major, `/v1.0/` the minor, `/v1.0.0/` is frozen. Its own brief says the pattern was "Written down nowhere until now".
2. https://sgit.ai/docs/guidance/repositories.md, JavaScript row, the same as estate rules; also: one version number bumped on every push and shown in the chrome; a reality file; tests against real things, no mocks; a schema round-trip invariant. "A large single-file app is a build output, never a source."
3. https://sgit.ai/docs/guidance/llms.txt: version everything, show the version, link what changed; versions/index.json with one file per version naming its commit.
4. https://coding.sgit.ai/html/ and /css/: classes for styling, data-* for behaviour; ARIA on every interactive element; every colour a token; :host scoping.
5. https://nfrs.sgit.ai/: no mocks; assert on contracts; build once, verify before naming; generate or date every number.
6. A live example: voicedebrief.ai (v0.1.33) serves its components from `/components/wa-<name>/v0/v0.1/v0.1.N/` (e.g. wa-chat-panel v0.1.2), each a triplet extending SgComponent from dev.tools.sgraph.ai.

Not written anywhere I could find (the follow-up Dinis asked for): a `/latest/` alias (voicedebrief.ai answers 404 for /latest/ and for partial pins), "API first" as a named rule, and a schema upgrade path. Org-wide GitHub code search was not available to this session, so that search is unverified, not a true negative. Proposed: the three missing pieces are written up by the CRM team as section 4 below, and offered to whoever keeps coding.sgit.ai.

## Where the CRM is today (Site__Tool__CRM dev d6e0660)
- No web components at all (no customElements, attachShadow or HTMLElement outside vendor).
- crm/site/app.js 2,206 lines; crm/model/crm.mjs 3,202 lines and 229 exports; 23 innerHTML writes (17 in app.js); about 480 lines of HTML in template strings in app.js, 224 in admin/pages.mjs.
- Good already: CSS kept in 27 .css files, no inline style; strict CSP (script-src 'self'; style-src 'self'); vendor code in versioned folders with VENDOR.json (sg-vault/v0.2.3, pki/v0.2.28 ...); /api/v1/crm.mjs, frozen, built from an allow-list, sha256 per file on its spec page ("a change is /api/v2/").
- Schemas: 56 ids, all crm.*/1; 34 JSON Schema files; VAULT_SCHEMAS warns on an unknown schema but nothing upgrades one; the only migration is boardMigration (a pure dry run, applied in memory).
- Tests: 61 files, about 5,900 lines.

## The proposal
1. Components, by the coding.sgit.ai rules: every UI piece a native web component, triplet files, extending the shared SgComponent (pinned to a full version path, with Subresource Integrity, since the CSP allows only 'self': either vendor it into crm/vendor/sg-component/v1.0.0/ or ask for dev.tools.sgraph.ai to be allow-listed; I propose vendoring, which keeps the CSP as it is). Prefix `crm-`. First set, in this order because each is small and already needed: crm-drawer (Ask and Feedback, the agreed layout in plan.md), crm-ask, crm-feedback, crm-write-result (patch B), crm-requests-list (patch I), crm-person-card (R15). app.js shrinks by moving each page into a component; no big-bang rewrite.
2. Versioned folders, API first: published code under `site/v/<x.y.z>/` (frozen once pushed) with `site/latest/` as a copy of the newest, and the same for each component (`components/crm-drawer/v0/v0.1/v0.1.0/`). The app's index.html loads by full version path, so a page always names the exact code it runs; `/latest/` is for people and agents reading, never for a page's own imports. versions/index.json lists every version with its commit and a one-line change; the version shows in the header and links to its diff. /api/v1/ stays as it is and becomes the model's public face; the model (crm.mjs) splits into modules behind it (vault, board, contacts, follow-ups, admin) with /api/v2/ when the surface changes.
3. JSON first: every list, label set, menu and page definition the UI draws from is a JSON file (some read from the vault), with a schema; the component renders it. Admin pages move from HTML strings at build time to the same components reading /data/*.json.
4. Schema upgrade path (the missing write-up): every schema id carries its version (crm.lead/1, /2); for each step an `upgrade/<id>-1-to-2.mjs`, pure, with a test that round-trips a /1 file to /2 and back where it can, and a written decision of how far back we read. The app reads /1 and /2, writes only the newest, and says so on the page when it upgrades a vault file; nothing is overwritten in the vault (a new file, per sgit.ai's immutable saves) until the person agrees.
5. Experiments (R13) are the delivery path for all of this: a feature flag per experiment (the existing crm.flag.* pattern), 2 or 3 variants each, code loaded from its own versioned folder or from a vault until promoted; promotion means a version bump and the component moving into the main set. Security F-B1 (high, cl-2.crm.security, Site__Agent__Security 8cbaaab): code loaded from a vault must never run on the origin that holds vault keys and tokens; it runs in an opaque-origin sandbox (iframe sandbox without allow-same-origin, talking by postMessage) or on another origin, and is promoted only as signed, versioned files.
6. Quality gates, with QA: tests against real files, no mocks; a component test per component (renders from fixture JSON, ARIA present, events namespaced); the reality file (what the CRM actually does today) kept in the repository; check.sh gains a check that no new innerHTML or HTML template string lands outside a component's .html file.

## Order, each step its own signed patch for cl-4.crm.keeper
1. Vendor SgComponent; add versions/index.json and the header version link. 2. crm-drawer, crm-ask, crm-feedback (with the drawer work Dinis orders). 3. The version-folder build (`site/v/<x.y.z>/`, `site/latest/`) in build-site.mjs. 4. The schema upgrade module and its first real use. 5. Move pages out of app.js one at a time, tests kept green at each step.

## Open, for Dinis via my parent
- Vendor SgComponent (keeps the CSP) or allow-list dev.tools.sgraph.ai?
- Is `/latest/` meant to be loadable by pages, or for reading only (my proposal: reading only, pages pin)?
- How far back must the CRM read old vault files (my proposal: one major version, with an upgrade offered)?
