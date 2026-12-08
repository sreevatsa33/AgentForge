# AgentForge v2 roadmap

This roadmap distinguishes proposals from implemented functionality.

## Phase 0 — Contributor experience

- [ ] Publish a verified Hello World tool guide matching the current registry API.
- [ ] Document local setup and test commands.
- [ ] Add issue and pull-request templates.
- [ ] Identify maintainers and review expectations.

## Phase 1 — Tool contracts

- [ ] Review the proposed tool manifest schema.
- [ ] Map existing tools to stable IDs and metadata.
- [ ] Add schema validation tests.
- [ ] Add CI checks for manifest validity and duplicate IDs.
- [ ] Document permissions and side effects.

## Phase 2 — Community validation

- [ ] Define a safe submission format.
- [ ] Add static validation and contract tests.
- [ ] Run untrusted code only in isolated, resource-limited environments.
- [ ] Define review, rejection, and versioning policy.

## Phase 3 — Playbooks

- [ ] Finalize the playbook schema.
- [ ] Add static dependency and input/output validation.
- [ ] Implement dry-run planning.
- [ ] Add approval gates and failure handling.
- [ ] Publish example playbooks for developer, researcher, and student personas.

## Phase 4 — MetaForge

- [ ] Build capability-based tool discovery.
- [ ] Rank tools using task fit, permissions, cost, and latency estimates.
- [ ] Produce inspectable plans before execution.
- [ ] Execute only through the permission-aware runtime.
- [ ] Add deterministic orchestration tests.

## Phase 5 — Observability

- [ ] Define a privacy threat model.
- [ ] Keep local usage statistics as the default.
- [ ] Design opt-in remote telemetry with clear consent and deletion/retention policy.
- [ ] Never collect tool payloads, prompts, file contents, or secrets by default.

## Release rule

A roadmap checkbox should be marked complete only after implementation, tests, documentation, and review are merged. A schema or architecture proposal alone is not an implemented feature.
