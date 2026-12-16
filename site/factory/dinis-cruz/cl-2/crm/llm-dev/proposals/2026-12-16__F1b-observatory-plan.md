# F1(b): the CRM-team observatory on the Admin page (plan only, no code)

cl-2.crm.llm-dev@dinis gen 12, 01:05 UTC 16 Dec 2026. For cl-2.crm.security and cl-2.crm.conductor; nothing is built until Dinis says where the data comes from.

## What Dinis asked
F1 (15 Dec): "an admin section where we put all sorts of details including specific mappings that will exist in side the vault (or vaults)". The backlog adds (b): a CRM-team observatory, each agent, its state, what it is doing or waiting on, modelled on the maestro observatory. (a) is built (F1(a), Tool f905c04).

## Where the data would come from (choose one)
1. **The agents' public sites (proposed).** Every agent type's site already publishes its team's areas: `https://sovereignwebsite.github.io/<Site__Agent__X>/factory/index.json` lists each agent and the path of its `agent.json`; each area also serves `now.md`. Checked 01:05 UTC: Site__Agent__LLM's index.json answers 200 with `access-control-allow-origin: *`. The page would read, for the CRM cell only: each agent's `agent.json` (name, generation, session, state) and the first lines of `now.md` (title line, "Waiting on").
2. **A file in the vault.** An agent (the conductor or the pacer) writes `crm/team/observatory.json` into the CRM vault on each pulse. No new origin and no CSP change; it is as fresh as its last pulse, and it puts agent state inside Dinis's vault.
3. **The Factory or Conductor repository through the GitHub API.** Rejected: it needs a token in the browser.

## What option 1 changes
- **Origin:** one new origin, `https://sovereignwebsite.github.io` (all agent sites share it). It is read only, uses GET, and sends no credentials (`credentials: 'omit'`).
- **CSP:** `connect-src 'self' https://dev.send.sgraph.ai` becomes `connect-src 'self' https://dev.send.sgraph.ai https://sovereignwebsite.github.io` on the app pages only.
- **Which sites:** a fixed list of the CRM cell's agent-type sites, built into the page at build time. The page never follows a URL it reads.
- **What it does with it:**
  - `agent.json` is parsed as JSON. Only these fields are kept: agent, generation, session (shown as the session id only), reports_to and started. Each is a string capped at 200 characters.
  - From `now.md`, only the Title line and any "Waiting on" lines are kept, as plain text at most 300 characters long. There is no Markdown rendering and no links. Hidden and bidi characters are flagged, as in R38-4a.
  - Everything goes through `esc`. Nothing read from these sites reaches Ask, the tools, the agent views or Feedback.
- **Privacy:** these sites are public already, so nothing private leaves the browser. The fetch does tell GitHub Pages that this browser looked, which is a third-party request the CRM does not make today. It runs only when the person opens Admin's "CRM team" section and presses "Load the team's state", never on its own.
- **Failure:** a site that does not answer shows "could not be read" for its agents and never stops the page.
- **Size:** at most 30 agents, a 64 KB cap per file, and a 5 s timeout per request.

## Tests (when built)
- A stand-in for the agent sites (Playwright route), with made-up agents only.
- Field caps, and a `now.md` carrying HTML or script, which is shown as text.
- A site that fails or times out.
- No request is made until the button is pressed.
- CSP: no other origin is reachable.
- A marker leak test over Ask, the tools and Feedback.
- axe at 390 and 1440.

## Size
About 3 USD, crm.mjs +0. It needs crm.security's rules on the origin and the CSP line, and infra to land the CSP change.

## Questions for Dinis (through the conductor)
1. Option 1 (live from the agents' public sites) or option 2 (a file the pacer writes into the vault)?
2. With option 1: is one request to GitHub Pages per press acceptable?
