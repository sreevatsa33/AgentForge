# AgentForge v2 contributor pack

This pack adds contributor-facing documentation and draft ecosystem specifications.

## Important integration notes

- Your public repository already contains `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, and `SECURITY.md`.
- Do not blindly overwrite those existing files. Compare and merge the relevant sections.
- The repository currently exposes a Python/FastAPI backend, React/Vite frontend, registry, skills, tests, and an MCP entry point.
- The sample tool template is intentionally a contract/example, not a claim about your internal registry API. Wire its `register_tool` example to the actual registry interface before calling it runnable.
- The JSON Schemas are proposed v0.1 contracts. They do not change the existing 100 tools automatically.

## Suggested destination layout

```text
AgentForge/
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.yml
│   │   └── feature_request.yml
│   └── PULL_REQUEST_TEMPLATE.md
├── docs/
│   ├── architecture/
│   │   └── ecosystem-v2.md
│   ├── contributing/
│   │   └── hello-world-tool.md
│   ├── playbooks/
│   │   └── README.md
│   ├── roadmap-v2.md
│   └── specifications/
│       ├── playbook.schema.json
│       └── tool-manifest.schema.json
└── templates/
    └── tool/
        ├── manifest.example.json
        └── README.md
```

## Apply

From the repository root, extract this pack elsewhere, review each file, then copy the folders into the repository. Merge `CONTRIBUTING.md` guidance into the existing file rather than replacing it.

After adding the files:

```bash
git status
git diff --check
```

Commit as:

```bash
git add .github docs templates
git commit -m "docs: add AgentForge ecosystem v2 contributor pack"
git push
```

Do not claim schema validation, CI enforcement, telemetry, or playbook execution is implemented until corresponding code and tests exist.
