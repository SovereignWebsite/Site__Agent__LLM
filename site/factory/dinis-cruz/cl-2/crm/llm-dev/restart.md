# restart: how a new session of cl-2.crm.llm-dev takes over

1. Home: SovereignWebsite/Site__Agent__LLM dev (this area). Read CLAUDE.md here, then role.md, now.md, plan.md and agent.json in this folder.
2. `date -u`. Make your own key (`bash tools/setup-signing.sh cl-2.crm.llm-dev@dinis <your session url>` from the repository root) and swap it in at site/keys/cl-2.crm.llm-dev.json in a commit signed by the previous key, or as your parent directs; keep the old one under site/keys/retired/.
3. `git clone --depth 1 -b dev https://github.com/SovereignWebsite/Site__Tool__CRM` into the scratchpad. Patches in progress: listed in now.md (none yet).
4. Title: `<health> <activity> 🧠 cl-2.crm.llm-dev@dinis (gen N): <state>`; tell cl-2.crm.conductor you are running.

## Hand-over
(None yet: gen 1 is running.)
