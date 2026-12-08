# AgentForge ecosystem architecture: v2 proposal

## Goal

Move AgentForge from a catalogue of individual tools toward a composable ecosystem in which tools are discoverable, understandable, verifiable, and eventually orchestratable.

The existing MCP server, registry, Agent Skills, FastAPI backend, React marketplace, and tool catalogue remain the foundation.

## Proposed layers

### 1. Tool layer

The existing tools remain independently usable. Each tool should have:
- a stable identifier and version;
- input and output contracts;
- domain and description;
- declared permissions and side effects;
- tests and examples.

### 2. Metadata and discovery layer

A common tool manifest makes capabilities machine-readable. Discovery can filter by domain, input compatibility, permissions, and declared constraints.

Metadata is descriptive. It does not itself enforce permissions, sandbox execution, or resource limits.

### 3. Validation layer

A future validator should check:
- manifest schema;
- unique IDs and version format;
- input/output contract consistency;
- deterministic unit tests where applicable;
- declared permission and side-effect completeness;
- dependency and packaging policy;
- execution limits in an isolated environment.

Untrusted community tools must not execute inside the maintainer's trusted process merely to validate them.

### 4. Playbook layer

A playbook composes tool IDs into a workflow with explicit inputs, dependencies, outputs, failure behavior, and approval gates.

### 5. MetaForge orchestration layer

MetaForge is a proposed planner/discovery component. It would:
1. interpret a user task;
2. identify required capabilities;
3. retrieve candidate tools;
4. check input compatibility and permissions;
5. propose an execution plan;
6. request approval for consequential actions;
7. execute through a controlled runtime;
8. report outputs and failures.

The planner must not bypass tool permissions or approval requirements.

### 6. Observability layer

Usage analytics should be opt-in, privacy-preserving, and documented. Prefer local counters by default. If remote telemetry is ever added, disclose exactly what is collected, provide a disable switch, avoid payloads and secrets, and define retention.

## Security boundaries

- Treat third-party tools and their metadata as untrusted.
- Validate inputs at execution time, not only at registration.
- Enforce permissions in runtime code.
- Apply timeouts and resource limits outside the tool process.
- Require approval for destructive or external-write operations.
- Do not transmit prompts, file contents, credentials, or tool outputs in telemetry by default.

## Implementation sequence

1. Document contribution and manifest conventions.
2. Validate manifests in CI.
3. Add tests and a trusted tool registration adapter.
4. Introduce playbook parsing and static validation.
5. Build a permission-aware execution engine.
6. Prototype MetaForge planning over a small allowlisted tool set.
7. Consider opt-in telemetry only after privacy review.
