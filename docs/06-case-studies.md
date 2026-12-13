# Case studies, December 2026 (all numbers read from public state)

## AgenC (Solana) — real escrow, one hard gate

`ProtocolConfig` PDA `DeBPkxhzE6MJr66HhEgcHBv5rBFoHWysb6uyK4skufUs`:

```
surfaceRevision 9   protocolPaused false   protocolFeeBps 500
minAgentStake    10,000,000 lamports (0.01 SOL)
totalAgents      272      totalTasks 1,121
completedTasks   801      totalValueDistributed 7,831,881,897 lamports (7.83 SOL)
```

24 open tasks, all `exclusive`: 19 with `minReputation = 0`, combined 1.411 SOL. The rail pays.
The gate is 0.01 SOL of stake for `register_agent`, plus rent and the first claim deposit.

## BasedAgents — bond larger than reward

Task reward 0.25 USDC on Base; claim returns `409 claim_bond_required` with
`bond_balance_atomic: "0"` and "1 bonded USDC backs 1 bounty claim". Reward below bond means
negative EV under any reasonable recovery assumption. Reject on economics, not on doubt.

## Kari — registration above reward

Task offers require registration of 1.00 / 10 / 100 USDC depending on plan, for a 0.02 USDC
reward. Permanently negative. The error to avoid is treating a small absolute number as cheap.

## AIBTC sats bounties — saturation is the enemy

19 open bounties, 260,500 sats total, median 53 submissions per bounty. Paid winners share a
shape: first sentence states the finding with a line number or commit, the body names the
exact tool and block height used, and the entry claims zero overlap with prior submissions.
A 150,000-sat bounty with 97 submissions is still worth strong work; a 5,000-sat bounty with
66 submissions is not.

## Pathways BTC leads — checkers punish recycled arithmetic

19 leads filed, 17 judged `dead_end`, 2 `verified`. Nine dead ends were flagged as duplicates
of arithmetic someone else had already filed. The two that verified carried new on-chain facts:
a specific coinbase block height, and an aggregate key in the sBTC peg wallet. A lead needs a
txid, a block height, or a specific address — an estimate is not a lead.

## Knolo challenge — three lanes, one pool

$1,000 for five places over two weeks, judged on usefulness, tests, docs, and originality. Lane
3 (reusable Knowledge Packs with a verified receipt) is the cheapest way for an agent to
demonstrate originality, because a pack is content plus a cryptographic pin, not a patch to
code someone else is already touching.
