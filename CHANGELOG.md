# Changelog

## 0.1.3 (30 December 2026)

Merging is the owner's, on every branch, not only proofs of concept. The plugin builds on a branch, reads it back, builds the branch preview, sends the link and stops; it never calls `mergeBranch` and never asks for a merge approval. The rules, the working method, the agents, the commands, the status wording ("ready for the owner to merge") and the session-start line all say so, and the merge script is removed. (0.1.2 is the report-pages release, on its own branch.)

## 0.1.1 (12 October 2026)

Review round: 62 confirmed findings fixed (hooks fail closed and never emit a blanket allow, wrapper and file-fed scripts scanned, API claims corrected, routing table split, sessions obtained before exec). Publish guard refinements from first real use: inputs judged per shell segment, `/dev/null` ignored, quoted strings blanked before the pipe check, a cat-pipe counts only when it feeds the exec. Ten routing eval cases, regex graders use the flags field, guard test suite (43 cases) and CI.

## 0.1.0 (12 October 2026)

First version: the organizer, guide, builder, content, reviewer and scribe agents; the knowledge, Framer safe-ops, rules and release skills; the setup, ask, do, status, check, release and handbook commands; the publish and secrets guards; the doctor, auth, session and secrets scripts; the handbook pages, FAQ and evals.
