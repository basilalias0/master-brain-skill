# Brief: what a Master sends a worker (40 lines or fewer)

**Never shorten a brief into a one-line prompt.** The `Agent` prompt (or worker message) carries every field below; when it edits files, it always carries the `worktree` and `sync` lines word for word.

All paths are ABSOLUTE. A worktree does not contain the gitignored `master-brain/` folder. Fill every field; write `none` where empty.

```
task_id:      W-M#-n-slug
goal:         one sentence
locks:        [agreed LOCK items]
touches:      [file:line-range or symbol, from the code map or analyzer]
lane:         <BOARD lane>   (edit nothing outside it; list out-of-lane needs)
history:      [handoffs/ files, ACTION_LOG DL-#, FEATURE_INDEX rows]
master_dir:   <absolute path of the project's master-brain folder>
skill_dir:    <absolute path of the skills folder>
worktree:     own (Agent isolation: "worktree", or the worker chat's worktree) | none (read-only)
sync:         sync_base only (CAPABILITIES); never git merge/pull; on conflicts resolve, commit, then report
base_commit:  <SHA>  (verify with git merge-base --is-ancestor; commits are never pushed)
skills:       [modules]  (read <skill_dir>/modules/<name>/MODULE.md, then <master_dir>/overlay/<name>.md if present; missing: report, never install)
tools:        none | browser | <groups>   (default none: skip browser and connector tools unless the work is UI or a live check)
model_tier:   T0|T1|T2|T3   effort: low|medium|high|xhigh|max   score: N/10 (MODELS.md Effort score; Master applies; you never set them)
budget:       files read N, tool calls N (read-only about 25-40; fix worker: per-task, about 10 calls per item; read ranges; one job per agent)   (at the limit: needs-master + partial progress)
params:       research depth | tester phase | developer mode | lean level | audit profile
port / slot:  <dev port>; heavy slot only through scripts/lock.cjs; servers only via scripts/server.cjs start, stopped (stop <name>) before you report
invocation:   worker (never run the Master boot)
log:          <task type> T# <status>   (finished: copy this line into your LAST block with done or blocked as the status; add rework if you came back to the Master)
reply:        handoffs/W-M#-n.md (LAST block on top), then SendMessage Master the RESULT (core/RESULT.md)
```

Example (short): `goal: refuse a blank title on POST /items`, `touches: items/route:40-70`, `budget: files read 6, tool calls 20`, `tools: none`, `reply: handoffs/W-M2-3.md`.
Purpose per field: `goal` is the one-sentence finish line; `touches` stops the worker exploring; `budget` and `tools` bound cost; `locks` and `lane` bound blast radius.

The worker reads `LAWS_DIGEST.md` and this brief, then starts. Questions go to the Master only.
