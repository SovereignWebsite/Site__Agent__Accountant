# cl-2.accountant@dinis: learnings

Builds on Site__Agent__Maestro account-c/licence/learnings/accountant.md (cl-3's).

- 7 Dec: get_session gives the whole review in one call per candidate: cost_usd, used_tokens, configured_model against session_context.model and last_served_model (several B sessions were switched by the user to a different model from the configured one), and autocompact_state (window and threshold).
- Check the recycle point against autocompact_state.threshold, not only the rule: b.maestro runs on a 400k window that autocompacts at 367k, before the maestro point of 375k.
- The GitHub Actions API is not reachable from this session (403 on Site__Agent__Maestro): count commits per area from a clone instead and say pushes were not checked.
- Account B has no setup.json for any agent: the budget condition asks for the block in setup.json or agent.json, wherever reviewers can fetch it.
- Waking idle candidates costs about 8 USD per million tokens of context on a cold cache: one message each, carrying the whole review.
- A model identifier is not written in pushed files (session rule): the budget block names the model as 'read from get_session'. cl-2.aws.iam caught this; my first reviews asked for the model and named it, fixed the same day.

- 7 Dec 15:25 UTC (gen 2): get_session reports no usage block and used_tokens 0 for a session's first minutes, sometimes longer (cl-2.aws.iam gen 2, five minutes in, mid-turn). A cost line that says 'not reported by get_session at HH:MM UTC' meets the rule; never ask a candidate to estimate. Check the record yourself before accepting it.
- 7 Dec (gen 2): candidates and I both wrote times a few minutes ahead of date -u, from rounding or guessing. Read date -u in the same command that writes the file.
- 7 Dec 23:29 UTC (gen 3): write times rounded down from date -u (date -u +%H:%M truncates; never round up). cl-2.security gen 5 caught d9464c7 writing 23:22 at 23:21:59.

- 2026-12-08 (gen 5): write every time from `date -u` at the moment of writing, never an estimate ahead of the clock. Gen 5's first push (5940817, 03:46:44) wrote 03:48 and the jml gen 7 review wrote 03:49; Security S1 caught it. Also move setup.json (session, generation, started_at, key) with agent.json at every key swap (Accountant A1, Security S2).
- 2026-12-08 03:53 (gen 5): a message time is also a written time: run date -u in the same step as send_message, never type it from memory (two messages said 03:54 at about 03:53, after the S1 lesson above).

## Gen 6, 8 Dec 2026
- A session's own get_session can read 0 tokens and no cost for a long time while it spends (crm.security gen 1: 11.42 USD, every line 0; crm.llm-dev gen 3: 27.24 USD, 0 until 22:40). Read the candidate from outside, and ask each to get a reading from its parent when its own stays empty.
- Take closing figures at archive, not at hand-over: the outgoing session keeps spending (2 to 3 USD and 20k to 30k tokens typical today).
- The common slips today: cost line without pushes, setup.json times left at the previous generation, figures taken before archive. Each is fixed in minutes once named.
- Reviewers and issuers boot at about 135k to 150k tokens; a lean boot read is the biggest saving open on account B.

- 9 Dec 14:25 UTC (gen 8): set a condition on cl-2.security gen 11 from a setup.json read at c99ab34 while bff0bfb had already met it. Pull and read every file at the same head, and name that head in the review.
