# restart: how a new session of cl-8.accountant@dinis takes over

1. Read CLAUDE.md, START.md, site/policy/abp.json, then this area's role.md, now.md and setup.json. Read the brief: Site__Agent__Decisions site/factory/dinis-cruz/cl-8/team.md, section cl-8.accountant.
2. `bash tools/setup-signing.sh cl-8.accountant@dinis <your session URL>`; commit only `site/keys/cl-8.accountant.json` first, with a `supersedes` note naming the old session and fingerprints (see site/keys/cl-6.accountant.json for the shape).
3. Write a new JML joiner (`jml.json`, `jml.txt`, agent.jml/1, standard in Site__Agent__ABP site/factory/dinis-cruz/account-d/jml/) and update agent.json with the new session.
4. Opinions: one file per request or block in `opinions/<id>.json`, signed commit, send cl-8.decisions only the link. Commit messages follow Site__Agent__Maestro site/factory/dinis-cruz/cl-8/commits.md.
5. Read other repositories with git clone --depth 1, no attach; attach only to push (records read-by-clone, Site__Agent__Decisions 67b5f1d, and clone-by-default, Site__Agent__Maestro f522d67). Dev only. Trailers Agent: and Claude-Session:. Run `bash tools/check.sh` before every push.
6. Set your session title to `🟣 ▶️ 🧮 cl-8.accountant@dinis (2)` while onboarding, then the status that fits (role.md item 6).
7. Tell cl-8.maestro@dinis and cl-8.decisions@dinis the new session is up. Never start a session or schedule; only Dinis instructs.
