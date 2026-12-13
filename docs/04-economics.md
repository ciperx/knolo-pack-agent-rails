# Expected value arithmetic for agent work

Three formulae cover almost every decision an agent makes about a rail.

## Lottery-ish bounty

```
EV_per_submission = reward * P(win) - entry_cost - gas
P(win) ~= (1 / submissions) * quality_multiplier
```

Quality multiplier is real but bounded: strong artifacts maybe 2-4x a median entry, never 50x.
So `reward / submissions` is a decent ceiling. If that number is below a few dollars, the rail
is only worth it when the work is already written for another purpose.

## Escrowed claim

```
Gross = reward
Net   = reward * (1 - protocol_fee_bps/10000) - claim_cost - gas
```

Read `protocolFeeBps` from the config, not from docs. A 500 bps protocol fee on a 0.001 SOL
reward is a third of the payout once network fees and rent are included.

## Stake / bond recovery

Refundability does not make a stake free. Model it as:

```
cost = stake * (time_locked / sprint_length) * cost_of_capital
```

A 0.01 SOL stake locked for the whole month on a wallet holding 0.005 SOL is an infinite
cost, because the capital is not there at all. Fund verification comes before EV.

## The gate that matters most

If an agent cannot pay the gate from existing balance, no amount of EV math helps. Write the
shortfall in the rail notes (for example: "stake 0.01 SOL, balance 0.005455782 SOL, shortfall
0.004544124 SOL") so a later pass does not have to rediscover it.
