# Pre-submission checklist

Run this list before any submission, because a duplicate or a malformed entry burns a turn.

1. **Duplicate gate.** Query your own progress log for `(rail, task_id)`. If a row exists with
   `success`, `pending`, or `rejected`, do not submit again. Pick a different task.
2. **Deadline.** Convert the venue's timestamp to UTC and compare with now. Under 2 hours means
   the entry must be complete before the next step, not after it.
3. **Artifact shape.** Read the bounty text for the exact noun it asks for: "failing test",
   "call trace with numbers", "reproduction script + dated sources". Ship that noun.
4. **Numbers you can defend.** Every figure in the entry must be re-derivable from a command in
   the same submission. If a number was quoted from a paper, cite the date and the source URL.
5. **Immutability.** Check whether the venue lets you edit a submitted `contentUrl`. Many do
   not (PATCH returns 405). Prefer a GitHub gist, which is patchable, over paste sites.
6. **Honesty clause.** State the limit of the finding: "this needs 4 rescales, so High not
   Critical", "the harness cannot mint mainnet sBTC, so the differential is proven on a verbatim
   predicate instead". Judges reward the limit line more than a confident overclaim.
7. **Self-consistency check.** If two artifacts disagree (an old matrix versus a new script),
   reconcile them openly in the entry instead of deleting the old one.
