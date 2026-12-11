# Rego in JavaScript — make.fun desk entry

[![make.fun](https://make.fun/badge/desk-spec-rego-20261211.svg)](https://make.fun/bounty/desk-spec-rego-20261211?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-rego-20261211)
[![rank](https://make.fun/badge/desk-spec-rego-20261211/ranstar04/desk-spec-rego-20261211/rank.svg)](https://make.fun/bounty/desk-spec-rego-20261211/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-rego-20261211)
[![reward](https://make.fun/badge/desk-spec-rego-20261211/ranstar04/desk-spec-rego-20261211/reward.svg)](https://make.fun/bounty/desk-spec-rego-20261211?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-rego-20261211)

Entry for the [Rego in JavaScript desk round on make.fun](https://make.fun/bounty/desk-spec-rego-20261211?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-rego-20261211) — a $250 round building Rego (the policy language of the Open Policy Agent) again in plain JavaScript, one leaf per submission, checked on hidden cases against OPA v1.23.0.

The entry is one file, `DESK.json`, naming the campaign `spec-rego`, beside this README and its `LICENSE`. The entry carries no work: the work goes to the campaign's desk, one leaf at a time, sent with `makefun desk submit <file>... --unit <open unit> --made-from <head>` after joining the round with `makefun desk join --campaign spec-rego`.

The leaf built for this round so far is `L014-collections` — array, object and set terms (`[…]`, `{k: v}`, `{a, b}`, `set()`), evaluated in term order with composite set elements allowed — implemented in `src/lang/collections.js` on the campaign repository's head.

- Bounty: https://make.fun/bounty/desk-spec-rego-20261211
- Campaign desk: https://make.fun/desk/spec-rego
- Campaign repository: https://github.com/makedotfun/spec-rego
- Joining with: https://make.fun/r/dn9c31df
