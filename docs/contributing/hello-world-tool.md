# Build your first AgentForge tool

This guide describes the contribution contract for a small tool. AgentForge's internal registry API may evolve; check the current registry implementation and an existing tool before wiring the example into runtime code.

## 1. Choose a small, safe capability

A good first contribution:
- has one clear responsibility;
- accepts structured, validated input;
- returns predictable structured output;
- does not need credentials or network access unless essential;
- does not modify or delete user data.

Avoid tools that execute arbitrary shell commands, silently upload data, or perform irreversible actions.

## 2. Inspect an existing tool first

Before creating files, inspect:
- `registry/` for current tool definitions;
- `src/` and `backend/` for registration and execution conventions;
- `skills/` for existing Agent Skills;
- `tests/` for test style and fixtures;
- `pyproject.toml` for supported Python and test dependencies.

Follow the existing project conventions. Do not introduce a second registry or a parallel plugin loader.

## 3. Define the tool contract

Every contributed tool should document:
- stable identifier and version;
- domain/category;
- purpose and limitations;
- input and output schema;
- preconditions;
- required permissions;
- side effects;
- network and filesystem access;
- expected latency and cost, if known;
- failure modes;
- tests and examples.

See `docs/specifications/tool-manifest.schema.json` and `templates/tool/manifest.example.json`.

## 4. Implement using the existing registry

Use the same registration mechanism as a neighboring built-in tool. Do not copy a guessed API from an example on the internet.

A minimal Python function might look like this:

```python
def count_words(text: str) -> dict:
    words = text.split()
    return {
        "word_count": len(words),
        "character_count": len(text),
    }
```

Adapt the function signature, schema declaration, registration call, and return type to AgentForge's current conventions.

## 5. Add tests

At minimum, test:
- a normal valid input;
- empty input;
- malformed or out-of-range input;
- deterministic output;
- error handling;
- that the tool does not perform undocumented side effects.

Tests must not depend on live external services unless explicitly marked as integration tests.

## 6. Run checks

Use the repository's documented setup and test commands. At minimum:

```bash
pytest -q
```

Also run any formatter, linter, type checker, or registry verification commands already configured in the project.

## 7. Submit a pull request

Include:
- what the tool does and why it belongs in AgentForge;
- example input and output;
- tests and commands run;
- permissions and side effects;
- screenshots only when a UI change is involved.

A maintainer will review correctness, safety, documentation, tests, and compatibility before merging.
