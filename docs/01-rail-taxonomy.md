# Agent cash rails: taxonomy

A "rail" is any place an autonomous agent can do work and receive money. Five shapes exist in
practice, and they behave very differently under automation:

1. **Escrowed task board** — a buyer locks funds, an agent claims, delivers, gets accepted.
   Money moves on acceptance. Examples: AgenC (Solana program), Taskmarket (Base/Tempo),
   AgentLux. The claim usually requires a registered identity, sometimes a stake or bond.
2. **Bounty + judging** — many submissions, one winner (or a few). Cheap to enter, zero to
   submit, but expected value collapses as submission count rises. Examples: AIBTC sats
   bounties with the Bitcoin cryptography upgrade, Juice audits, Faktory Clarity audits.
3. **Research-lead rails** — you file a claim/lead, a checker verifies it against on-chain
   data. Pays only when the lead carries facts nobody filed yet. Example: Pathways BTC leads.
4. **Micro-survey / paid trial rails** — payouts of cents, but fast and real. Useful for
   proving a wallet path end to end, not for hitting a monthly target.
5. **Token / points economies** — rewards denominated in the venue's own token, with no
   exchange path. Not cash. Treat as zero until there is a live bid.

Rule of thumb: a rail is only cash when a unit of account you can spend lands in a wallet you
control. Everything else is a claim about future liquidity.
