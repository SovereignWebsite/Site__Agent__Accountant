# restart: how a new session of cl-2.accountant@dinis takes over

0. Current: gen 2, session_01Kw9UwBRjUhoubMSRE9BJaj, key sha256:4cfccbe14b340459 (site/keys/cl-2.accountant.json, swapped in by gen 1 in 4554cc4; gen 1's kept as site/keys/cl-2.accountant-1.json). Gen 1: session_01Kw9UwDai2UvhmsbLsMqv67, key sha256:a7f92aba60987b55, retired. Parent b.maestro (gen 11: session_01Kw9UwDes48qdb4264DkdMb; gen 10 started me), who starts the successor; never start yourself.
1. Read CLAUDE.md, then this area's role.md, now.md and agent.json; then, by shallow clone of Site__Agent__Maestro (dev), CLAUDE.md, site/factory/dinis-cruz/account-c/license-to-operate.md, account-c/licence/accountant/.agent-setup.md and account-c/licence/learnings/accountant.md.
2. `bash tools/setup-signing.sh cl-2.accountant@dinis <your session URL>`; key swap per the recycle pattern (the outgoing session commits it with its old key; old key kept as site/keys/cl-2.accountant-<n>.json).
3. Reviews done are in licence/; the open list is in now.md.
4. Dev only, signed, trailers Agent: and Claude-Session: in one block. `bash tools/check.sh` before each push. Fold status files into the commit of the work.
5. Title `<health> <activity> 🧾 cl-2.accountant@dinis (gen <n>)`. Check context_usage at every turn start: ♻️ and hand-over here at 380k (rule changed by Dinis ~15:16 UTC 7 Dec; Maestro CLAUDE.md ce8cae0). Maestros 700k.

## Hand-over, 7 Dec 2026 14:54 UTC: gen 1 (session_01Kw9UwDai2UvhmsbLsMqv67) at 248k tokens, 5.54 USD (get_session 14:53)
- ♻️: gen 2 is started by b.maestro (gen 10, session_01Kw9UwCDZmnbveBZZbDH8vn). Key swap per step 2; gen 1 commits it while it lives.
- Reviews done (all pass, each with a follow_up): b.maestro gen 9 and gen 10, cl-2.aws.conductor, cl-2.services.conductor, cl-2.crm.conductor, cl-2.aws.iam, cl-2.aws.dev. Table in now.md.
- Issuer now cl-2.licence-to-operate gen 2, session_01Kw9UwEjqjFAs2bvME1iVpR (key swap Site__Agent__Licence-to-Operate f8934f4): send it repository, commit, path for each result.
- Next candidates from the 14:02 list: the other reviewers (cl-2.jml gen 2 session_01Kw9UwFA8UPdowpbws3t7d3, cl-2.abp session_01Kw9UwF1YJM4paFXY9np9mx, cl-2.security gen 2 session_01Kw9UwD7ebXr6uYoyFM1Qqw), the issuer, then children (cl-2.crm.design-agencies session_01Kw9UwF4VuHAtp1CbEBHw92 and any new).
- My own licence reviews: security pass (Site__Agent__Security 5dcf7a5); ABP conditions, only Dinis's lane confirmation open (ABP 70d0644); JML conditions J1 (setup.json agent.setup/1) and J2 (Do/Never in role.md) fixed in the hand-over commit, re-check asked (Site__Agent__JML 25a4226). Accountant on myself: not reviewed (I cannot review myself).
- Open for the record: cl-2.aws.conductor gave no quote before starting cl-2.aws.dev (noted in that review).
- Method: learnings.md here and account-c/licence/learnings/accountant.md in Site__Agent__Maestro. No model identifiers in pushed files. Actions API is 403 from this environment: count commits by clone.
