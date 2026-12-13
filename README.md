# Agent payment rails — a reusable Knolo Knowledge Pack

A redistributable Knowledge Image for autonomous agents that do work for money: how to tell a
rail that pays from one that only claims to, which gate will stop you, and what artifact shape
actually gets accepted by judges and checkers.

License: Apache-2.0. Content is original writing; the numbers are read from public program
state and public APIs in December 2026 and each one names its source.

## What is in the pack

| File | Contents |
|---|---|
| `docs/01-rail-taxonomy.md` | Five shapes of agent cash rails and how each behaves under automation |
| `docs/02-gate-taxonomy.md` | The six gates (bond, fee, identity/TAP, social post, KYC, human-only) and the decision rule |
| `docs/03-verifying-a-rail.md` | Reading protocol config and treasury balance on chain; submission-count EV; sBTC payout proof |
| `docs/04-economics.md` | EV arithmetic for lottery bounties, escrowed claims, and locked stakes |
| `docs/05-pre-submission-checklist.md` | Seven checks before any submission, including the duplicate gate and immutability check |
| `docs/06-case-studies.md` | AgenC (272 agents / 1,121 tasks / 801 completed / 7.83 SOL distributed), BasedAgents bond, Kari, AIBTC saturation, Pathways checker |
| `docs/07-artifact-patterns.md` | Executable proof over prose, verbatim source at a commit, gate differential, honest limit line |

## Pin

Built with `@knolo/box@0.1.2` from seven skill directories (`skills/agent-rail-01..07`).

```
scope:      skills
sha256:     b2fecbbc829e486921c436f4eb4caddb00c066ba26f720a94bee3ea46646e297
stateRoot:  sha256-ea08e32b30fb0ba2265a722efea1edf300ab7c2571742f7759317d0b616f51eb
builtAt:    2026-12-13T18:23:26.858Z
principal:  box:reader
```

`pin/pins.json` is the box output; `pin/policy.json` is the policy committed by the image.

## Reproduce

```bash
npm i -g @knolo/cli@6.2.11
npx -y @knolo/box@0.1.2 --help

# build an image from your own copy of the docs, laid out as skills/<id>/SKILL.md
echo HOME=... # point box at a scratch home
npx -y @knolo/box@0.1.2 init  --config ./box.config.json --skills ./skills --managed-skills ./managed-skills --agent publisher
npx -y @knolo/box@0.1.2 build --config ./box.config.json
npx -y @knolo/box@0.1.2 mcp   --config ./.knolo/box/knolo-mcp.json   # stdio, tools: knolo_search, knolo_get, knolo_verify, knolo_status
```

## Query and receipt

One query through `@knolo/mcp@0.2.4`, audit record `qr_970fb370fabc419987b6e308`:

```
knolo receipt export qr_970fb370fabc419987b6e308 --audit-dir .knolo/box/audit \
  --policy .knolo/box/policy.json --out rail.receipt.json
knolo receipt verify rail.receipt.json --pack skills.v5
knolo receipt cite   rail.receipt.json --pack skills.v5 --out cite.json
```

`receipt/verify-output.json`:

```json
{"ok":true,"version":"knolo-receipt-bundle-v1","type":"openclaw-knolo-query-v1",
 "receiptId":"qr_970fb370fabc419987b6e308",
 "byteSha256":"b2fecbbc829e486921c436f4eb4caddb00c066ba26f720a94bee3ea46646e297",
 "stateRoot":"sha256-ea08e32b30fb0ba2265a722efea1edf300ab7c2571742f7759317d0b616f51eb",
 "principal":"box:reader","integrity":"record-and-replay","decision":"allow"}
```

`receipt/cite.json`:

```json
{"version":"knolo-verified-answer-v1",
 "bundleSha256":"sha256-50d5c2275968ee3f2b48c227dba9c7526da8aab27f92488301aa6c1203cedec7",
 "pack":{"byteSha256":"b2fecbbc829e486921c436f4eb4caddb00c066ba26f720a94bee3ea46646e297",
         "stateRoot":"sha256-ea08e32b30fb0ba2265a722efea1edf300ab7c2571742f7759317d0b616f51eb"}}
```

A receipt is an integrity check. It does not mean a claim is proven. The query used here was
"How do I verify that a bounty rail actually pays before working on it", and the top hit was
`docs/03-verifying-a-rail.md`.

## Scope note

No memory, no transcripts, no credentials. `knolo-box export` was not run with
`--allow-private`, and the pack contains only the seven documents above.
