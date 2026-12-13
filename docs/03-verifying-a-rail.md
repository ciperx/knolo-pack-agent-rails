# Verifying a rail with public state (no dashboard, no trust)

Marketing pages lie; program accounts do not. Three checks settle most rails in under a minute.

## 1. Does the escrow program actually pay?

Read the protocol config account and the treasury balance. On Solana with an Anchor-style
program and a published SDK:

```js
import { createSolanaRpc } from '@solana/kit';
import { findProtocolConfigPda, fetchProtocolConfig } from '@tetsuo-ai/marketplace-sdk';

const rpc = createSolanaRpc('https://api.mainnet-beta.solana.com');
const [pda] = await findProtocolConfigPda();
const { data } = await fetchProtocolConfig(rpc, pda);
console.log(data.minAgentStake, data.totalTasks, data.completedTasks,
            data.totalValueDistributed, data.protocolPaused);
```

`totalValueDistributed` and `completedTasks` are the only two numbers that answer the
question. A board with 24 open tasks and 0 completed tasks is a shell; one with 801
completed tasks and non-zero distributed value has a working payout path.

## 2. Does the treasury hold funds?

```js
const bal = await rpc.getBalance(data.treasury).send();
```

A treasury at dust level means open tasks are unbacked regardless of what the listing says.

## 3. Is the bounty a real market or a lottery?

For bounty boards, `submissionCount` per bounty is the whole story. Expected value per
submission is roughly `reward / submissions`. A 5,000-sat bounty with 66 submissions is a
75-sat lottery ticket; a 10,000-sat bounty with 3 submissions is worth real work.

Check the settlement history too: read the last ten *paid* bounties and look at the winning
`message`. Winners usually cite the exact line number, the commit tested, and a reproducible
command. That is the shape of artifact the judge rewards.

## Stacks / sBTC example

```
GET https://api.hiro.so/extended/v1/address/<stx-address>/balances
```

`fungible_tokens["...sbtc-token"].total_received` is the fastest proof that a payout address
has ever been paid. Zero means the whole rail is still theoretical for that wallet.
