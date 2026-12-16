# Rego Desk Entry — Friday 11 December Round

![make.fun competition](https://make.fun/badge/desk-spec-rego-20261211.svg)
![rank](https://make.fun/badge/desk-spec-rego-20261211/linjiangyu52-coder/desk-rego-20261211-p349/rank.svg)
![reward](https://make.fun/badge/desk-spec-rego-20261211/linjiangyu52-coder/desk-rego-20261211-p349/reward.svg)

Entry for the [Rego in JavaScript desk round: Friday 11 December 2026](https://make.fun/bounty/desk-spec-rego-20261211) on make.fun.

This repository is the desk entry for the `spec-rego` campaign. It holds a
single `DESK.json` naming the campaign, beside this README and the MIT
licence. The campaign rebuilds Rego, the policy language of the Open Policy
Agent, in plain JavaScript with no dependencies, one leaf of a published
design at a time; each leaf is checked on the campaign desk against outcomes
computed from OPA v1.23.0. The entry itself carries no work — it is how the
account takes part in this round, and credited leaves are what score.

## How scoring works

Leaves of the design are sent to the campaign desk one at a time. A leaf is
credited when every hidden case for it newly passes against OPA v1.23.0's
outcomes, nothing already passing breaks, its parent leaves have landed, and
the code quality gate passes. Each credited leaf counts its design weight in
points; the accounts with the most points from leaves credited during the
168-hour round share the prize over 50 places. An entry with no credited
leaf takes no place.
