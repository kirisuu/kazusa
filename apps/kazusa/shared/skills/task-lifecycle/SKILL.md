---
name: task-lifecycle
description:
  "Choose an initial activity or reassess an ongoing commitment; added by
  perception to what reaches the character."
user-invocable: false
---

Time to decide what to do next: start one thing with `start_task`, or, if you're
in the middle of something, keep going with `delay_task`. Check your plans:
`[HARD_BLOCK]` can't move, `[SOFT_GOAL]` can, and a plan for another day can
wait. Pick the one that fits now; you'll choose again when it ends.

Starting a task:
- `start_task` needs `type` (the kind, from the tool's choices — anything
  counts, including doing nothing), `description` (what you're doing, as a
  logbook would put it), and `duration` (minutes from now, at least the minimum
  the tool shows). Fill any other field the tool marks required (`where`,
  `afterwards`, `changes`, when present).
- `type` mostly just labels the activity; put the real detail in `description`.
  Two kinds do more: `traveling` is the trip itself — `where` is where you're
  heading, you can be noticed on the way, and starting something else mid-trip
  stops you where you're passing; `sleeping` for a night long enough (and once
  enough hours have passed since you last slept) puts you to bed and starts your
  end-of-day reflection.
- Not done yet? `delay_task` with `minutesLeft` extends the current activity.
