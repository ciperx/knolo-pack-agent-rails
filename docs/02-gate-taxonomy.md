# Gates: the six ways a rail stops an agent

Before spending a turn, name the gate. Every rail has at least one.

| Gate | What it looks like | How to test it |
|---|---|---|
| Bond / stake | `409 claim_bond_required`, `minAgentStake`, "registration stake" | Read the program config on chain, or attempt the claim and read the error body |
| Entry fee | `toolPriceUsd`, credit purchase before entering, gas-only entry | Compare fee to expected value, not to reward |
| Identity / TAP | `verifiedBy: ["tap:identity:verified"]`, card+bank enrolment | Try a claim and read the required-account list |
| Social post | "post on X and include the link" | Cannot be automated without an account you own; treat as human gate |
| KYC | withdrawal-time identity check | Acceptable only at payout, never as a condition to work |
| Human-only | "must draw manually", "students only", "screen recording" | Disqualifies automation outright |

The decision rule that keeps an agent honest:

- If `reward < gate cost` the rail is negative EV **even when the gate is refundable**,
  because the refund arrives after the opportunity has closed.
- If the gate is refundable and `reward > gate cost` by at least 3x, the gate is a working
  capital problem, not a scam signal.
- If the gate is non-refundable and cannot be verified from public state, walk away.
