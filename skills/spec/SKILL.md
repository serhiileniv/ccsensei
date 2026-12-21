---
name: spec
description: Write a design spec at docs/specs/<slug>.md, then stop for approval. Refuses trivial work. Use before a feature, redesign, or change touching more than one subsystem.
argument-hint: "<slug or short description>"
---

# /ccs:spec

Non-trivial work starts with a spec, not code. This writes it, shows it, and stops.

## Preflight

`git fetch` if `origin` exists, then print one line: `repo <owner/name> · branch <b> · base <origin/x @ sha | none> · clean|dirty`.
Stop and ask only if: the request names another repo or path · the local base is behind
`origin/<base>`.

## Step 0 — refuse trivial work

A typo, a one-line bug, an obvious test does **not** get a spec. Say so in one line and
stop. Ceremony scales to blast radius.

Write a spec when the change touches more than one subsystem, adds a dependency or a
public contract, or has a real design choice in it.

## Step 1 — read before writing

Ground the spec in what exists. Never describe the current state from memory:

- the files the change would touch, and the conventions already in them
- prior specs in `docs/specs/`
- what the repo already does that this would duplicate
- every external API, model, licence, quota or package name the design relies on: probe it
  now, or mark it `unverified` in `Current state`

If nothing similar exists, say that explicitly. Do not invent a pattern to mirror.

More than one subsystem, and too much code to read whole → launch 2–3 read-only explorer
subagents **in parallel**, each on a different one: the closest existing feature, the flow the change cuts through, the tests around
it. Each returns entry points, the call path with `file:line`, and the 5–10 files that matter.
Read those files yourself before designing: a summary is a pointer, not a fact.
No subagent tool → do the same passes one at a time.

Then list what the request leaves open: edge cases, errors, compatibility, performance, scope.
An answer that would change the whole design → ask now, before drafting. The rest go to
`Open questions` with a default.

## Step 2 — write `docs/specs/<slug>.md`

Create the directory if missing. Slug: lowercase, hyphens, no dates.

```markdown
# Spec: <title>

## Goal
What this is for, in two or three sentences. Not a feature list.

## How it's used
Who triggers it, how (automatic | flag | command | UI), and what they see. One line each.

## Non-goals
What this deliberately does not do, each with the reason it was excluded.

## Current state
What exists today, with file paths. Facts read from the repo, not recollection.

## Proposed design
Concrete. Layouts, formats, APIs, invariants, command tables, file trees.
A reader must be able to build from this without asking what you meant.

## Alternatives
Only for a real design choice: the smallest change and the cleaner one, one line each with its
cost, then which one this spec takes and why. No real choice → omit the section.

## Acceptance criteria
- [ ] Checkable statements. Each one either passes or fails.

## Open questions
Numbered. Only what the spec genuinely cannot settle — not questions you could
answer by reading the code. Each ends with `Default: <recommended answer>`.
```

## Step 3 — KISS the whole thing

Before showing it, cut the draft to the **Writing** rules at the end of this file.

## Step 4 — gate

Report the path. Restate `How it's used` first: it's where designs get rejected after
they're built. Then the open questions, as questions, each with its default. Then **stop**.

Do not write code until the user approves. "modify: …" means revise the spec and gate
again. Approval without answers accepts the defaults: write them into the spec as
settled before implementing.

## After approval

The spec is the design record, not scaffolding:

- implement it with `/ccs:implement docs/specs/<slug>.md`
- when the design changes mid-implementation, **update the spec in the same commit**
- keep it after shipping — `docs/` stays the user-facing doc, `docs/specs/` is the record

## Writing

One line where one line does. Answer first. State the fact, not the story behind it — no
narrating what was tried, no paragraph restating the line above.
Two things always stay: **why** a non-obvious decision was made, and **what a check cannot do**.
Caveats and risks still get said, one line each.

Outcome: success = approved · partial = approved after `modify:` rounds · failed = abandoned.
Write the report when the spec is approved or abandoned, not at the gate.

## Report

Last step, every run, whatever the outcome: write `.ccs/reports/<skill>/<YYYY-MM-DD>-<slug>.md`
in the main checkout, never in a linked worktree (it dies with the worktree): the first path of
`git worktree list`. A submodule or a bare repo → `git rev-parse --show-toplevel`; no git → the
current directory. Name taken → add `-2`.
Add `.ccs/` to the file `git rev-parse --git-path info/exclude` names, if missing. One line per
field, no secrets, tokens or customer data. Print the path.

```
---
skill: <skill>
date: <YYYY-MM-DD>
repo: <owner/name>
target: <argument, one line>
outcome: success | partial | failed
learned: false
---

Used: <tools, CLIs, MCPs, files that did the work>
Found: <the result, one or two lines>
Friction: <what slowed or blocked it; a user correction; "none">
```
