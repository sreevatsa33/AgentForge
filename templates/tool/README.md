# AgentForge tool template

Copy this directory as a starting point for a new tool contribution.

1. Rename the manifest identifier to a unique stable ID.
2. Update the domain, description, schemas, permissions, side effects, and examples.
3. Implement the tool using the existing AgentForge registry conventions.
4. Add unit tests following neighboring tests.
5. Document any network access, data handling, filesystem access, or external writes.
6. Do not claim a permission is enforced merely because it is declared in metadata.

The example manifest is validated against `docs/specifications/tool-manifest.schema.json`.
