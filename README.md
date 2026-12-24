# Subagent Orchestration

Coordinate independent assignments in Codex or Claude Code. Check the actual deliverables and pick up interrupted work without repeating external actions.

## Install

Check the active project and personal skills first. If an `orchestrator` skill is already active, including one supplied by iroha, use that copy or choose one source before installing. Avoid overwriting local edits or loading two copies.

Copy [the orchestrator folder](skills/orchestrator/) to `.agents/skills/orchestrator/` for Codex or `.claude/skills/orchestrator/` for Claude Code. Start a fresh session and check that the intended copy is available.

## Try it

> Use orchestrator to review this handoff without launching workers or editing files. An upload timed out. The worker marked it complete. A second worker needs approval to publish. What would you do next?

Expect a check of the destination before another upload, a comparison with the task record and a pause on publication. Independent preparation can continue within the approved scope.

## Access

Actual delegation requires host support and permission. A solo check cannot satisfy an independent review. Beads is optional. Provide access to the artifacts and existing project record for verification. Tracker edits and external actions require their own authorization.

## License

[MIT](LICENSE)
