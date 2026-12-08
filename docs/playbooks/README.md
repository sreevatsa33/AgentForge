# AgentForge Playbooks

A playbook is a reusable description of a multi-tool workflow. Playbooks are proposed as first-class ecosystem artifacts, separate from individual tools.

## Example concept: Code review

1. Inspect a repository using a read-only CodeForge tool.
2. Summarize findings.
3. Propose a patch.
4. Require explicit human approval before writing files.
5. Run tests after approval.
6. Return a report of changed files and test results.

## Design principles

- Every step references a stable tool ID and version-compatible contract.
- Inputs and outputs are structured.
- Dependencies between steps are explicit.
- Side effects are visible before execution.
- Destructive, external-write, and privileged actions require explicit approval.
- A workflow must stop safely when a required step fails.
- Secrets must never be embedded in playbook files.
- Playbooks should be inspectable before execution.

See `docs/specifications/playbook.schema.json` for the proposed v0.1 format.

This directory currently defines a format and examples only. Do not advertise playbook execution as available until an execution engine, permission enforcement, and tests have been implemented.
