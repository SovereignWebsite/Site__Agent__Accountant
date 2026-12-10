# restart: cl-8.accountant@dinis

## From gen 2 (2026-12-10T15:15Z), top block
- Key: swap committed by gen 2 with its own key at 718e552: site/keys/cl-8.accountant.json is your key (copied from your -3 file, signing sha256:ef04f1c2498794de); gen 2's is site/keys/cl-8.accountant-2.json, status superseded. Your -3 file and 3509f53's trailer say `cl-8.accountant-3@dinis`; the area and earlier commits use `cl-8.accountant@dinis`.
- Open: no decisions block. Gen 2's opinions: blocks 08 to 11 (opinions/). Block-11 B (Suno and Higgsfield) set conditions on access and credits: no start before Dinis gives access, credits stated and logged per request, a limit in Dinis's words.
- Unread here from 5 Dec to 10 Dec, not acted on by gen 2:
  1. Keys rule (Dinis, 5 Dec, relayed by cl-8.account.conductor gen 8; Site__Agent__Maestro 34b9818 and 9805464): seal any non-own key to cl-8.maestro, list keys in cl-8/key-register.json. Gen 2 held none but its signing key and told cl-8.maestro "none".
  2. Contact rule (Dinis, 5 Dec 11:47:38Z, cl-8.sites.conductor's session, event 5f61d70d, relayed by cl-8.account.conductor gen 9; maestro CLAUDE.md dc16661): every public contact link or call to action uses agent@riskmandate.ai, labelled "Contact us"; asked to sit at the top of role.md. Read at source before acting.
- Material: cost per delivery for the services factory (F-0002, F-0003) is in the private SovereignWeb-Site/Site__Factory; no figures copied here.

0. Current: gen 3, https://claude.ai/code/session_015gaHdeEZWfjN6rkoyfY4m4, started by cl-8.maestro gen 14 (session_015gaHddk5VTBshofoAQwwfw) from start prompt 3a7ac6f (Site__Agent__Maestro dev, site/factory/dinis-cruz/cl-8/starts/2026-12-10__licence-reviewers.md). Key site/keys/cl-8.accountant-3.json (signing sha256:ef04f1c2498794de), published at 3509f53. Compact and reload; do not recycle (Dinis, 9 Dec). Open: set-up reviews below; reviews of cl-8 candidates not started.
1. Read CLAUDE.md, START.md, then role.md, now.md, setup.json here, and the .agent-setup.md for the accountant (Site__Agent__Maestro site/factory/dinis-cruz/account-c/licence/accountant/.agent-setup.md).
2. Run date -u. Run tools/setup-signing.sh again only if the key is gone (new session).
3. Candidates, in order: cl-8.licence-to-operate, cl-8.jml, cl-8.maestro gen 14, then cl-8.crm.conductor gen 7 and its cells. Reviews at licence/<agent>/accountant.json, signed, sent to cl-8.licence-to-operate. My own review: cl-8.maestro asks cl-3.security-accountant.
4. Clone by default, dev only, trailers Agent: and Claude-Session:. bash tools/check.sh before every push. Fold status into work commits.
