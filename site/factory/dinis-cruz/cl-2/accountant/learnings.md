# cl-2.accountant@dinis: learnings

Builds on Site__Agent__Maestro account-c/licence/learnings/accountant.md (cl-3's).

- 7 Dec: get_session gives the whole review in one call per candidate: cost_usd, used_tokens, configured_model against session_context.model and last_served_model (several B sessions were created on Fable and switched to Opus by the user), and autocompact_state (window and threshold).
- Check the recycle point against autocompact_state.threshold, not only the rule: b.maestro runs on a 400k window that autocompacts at 367k, before the maestro point of 375k.
- The GitHub Actions API is not reachable from this session (403 on Site__Agent__Maestro): count commits per area from a clone instead and say pushes were not checked.
- Account B has no setup.json for any agent: the budget condition asks for the block in setup.json or agent.json, wherever reviewers can fetch it.
- Waking idle candidates costs about 8 USD per million tokens of context on a cold cache: one message each, carrying the whole review.
