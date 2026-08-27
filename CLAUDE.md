# Project context

## What this is

A throwaway repository whose only job is to prove the gate: that checks run on
a pull request, that a red check blocks the merge button, and that the guard
refuses a change to a protected file. Nothing here is meant to be kept, and
nothing built here is meant to be reused.

## Stack

Node 20, npm. One component that renders a string and one test asserting it
renders that string, which is the whole of the product surface on purpose - the
subject under test is the gate, not the code.

## Commands

- Install: `npm install`
- Dev: `npm run dev`
- Typecheck / lint / test / build: `npm run typecheck`, `npm run lint`, `npm run test`, `npm run build`

The four scripts above are what CI runs. If one is renamed here, rename it in
`.github/workflows/ci.yml` in the same commit, or the gate silently stops
checking that thing.

## How work moves

Objectives become issues labelled `objective`. The orchestrator splits one into
2-5 child issues, each with acceptance criteria and one role label. A human
labels a child `agent:queued` when it is ready to run. Nothing runs itself.

Labels: `objective`, `agent:queued`, `agent:running`, `agent:review`,
`agent:blocked`, `needs-decomposition`, `role:researcher`, `role:designer`,
`role:engineer`.

## Standing rules

Acceptance criteria before work starts. Tests before merge. An ADR in
`docs/decisions/` for any schema or dependency change, in the same diff.

Three failed attempts on one issue means the issue was scoped wrong. Stop and
ask for decomposition rather than trying a fourth time.

Never edit `.github/workflows/`, `CODEOWNERS`, or anything under a plugin
directory. If the work seems to need it, say so in a comment and stop.

## Memory

Lessons specific to this repository live in `.claude/memory/<role>.md`, one file
per role, 40 lines each. They are proposed in a pull request, never written
silently. A lesson that has graduated into a test, a lint rule, or a type gets
deleted - the check enforces it now, and the sentence is competing for attention
with the lessons nothing enforces yet.
