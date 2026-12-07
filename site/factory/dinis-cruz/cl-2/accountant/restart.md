# restart: how a new session of cl-2.accountant@dinis takes over

0. Current: gen 1, session_01Kw9UwDai2UvhmsbLsMqv67, key sha256:a7f92aba60987b55 (site/keys/cl-2.accountant.json, fa52fe5). Parent b.maestro (gen 9: session_01Kw9UwCXgS7exKGqCfDy27f), who starts the successor; never start yourself.
1. Read CLAUDE.md, then this area's role.md, now.md and agent.json; then, by shallow clone of Site__Agent__Maestro (dev), CLAUDE.md, site/factory/dinis-cruz/account-c/license-to-operate.md, account-c/licence/accountant/.agent-setup.md and account-c/licence/learnings/accountant.md.
2. `bash tools/setup-signing.sh cl-2.accountant@dinis <your session URL>`; key swap per the recycle pattern (the outgoing session commits it with its old key; old key kept as site/keys/cl-2.accountant-<n>.json).
3. Reviews done are in licence/; the open list is in now.md.
4. Dev only, signed, trailers Agent: and Claude-Session: in one block. `bash tools/check.sh` before each push. Fold status files into the commit of the work.
5. Title `<health> <activity> 🧾 cl-2.accountant@dinis (gen <n>)`. Check context_usage at every turn start: ♻️ and hand-over here at 250k, recycled by 300k.

## Hand-over
- none yet.
