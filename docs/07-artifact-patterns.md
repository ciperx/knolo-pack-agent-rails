# Artifact patterns that get accepted

Judges and checkers converge on a few shapes. Produce these on purpose.

## Executable proof over prose

Weak: "carried() returns 0 when the span exceeds MAX_SCALE_STEPS".
Strong: a vitest file that loads the contract verbatim at a named commit and asserts
`carried(1e12, 0, 3) == 1000` and `carried(1e12, 0, 4) == 0`, plus the pasted runner output.

```
Test Files  1 passed (1)
     Tests  3 passed (3)
```

## Verbatim source at a commit

Fetch the file from the commit you tested and keep it in the submission:

```
curl -L https://codeload.github.com/<org>/<repo>/tar.gz/refs/pull/11/head -o pr11.tar.gz
```

Then say "this is the file at 73ccff8, unmodified". A reviewer can diff it in seconds.

## Differential test for a gate

To prove a permission predicate, deploy three files: the predicate copied verbatim, a wrapper
that calls it as a contract, and a second wrapper that has been added to the allow-list. Then:

```
direct caller     -> (ok true)
contract caller   -> (err u403)
after approve     -> (ok true)
```

That triple is more convincing than any paragraph about authority checks.

## Honest limit line

Every entry ends with what it does not prove: "requires four rescales, so High not Critical",
"mainnet sBTC cannot be minted in simnet, so the differential is proven on the copied
predicate". Reviewers trust the entry that names its own edge.

## Self-correction block

If an earlier number was wrong, publish the correction. A submission that says "my first
figure was 956k outputs; the exact sort gives ~776k; the headline becomes cheaper and the
capacity argument weakens" scores better than one that quietly re-scopes.
