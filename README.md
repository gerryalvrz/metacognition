# Metacognition

A lightweight, model- and harness-independent specification for monitoring and regulating agent cognition.

**Status:** v0.1 experimental integration pack, not an executable library or validated learning system.

The operational agent works normally. A separate, bounded periodic process reviews existing experiences and retains useful, tentative lessons about methods. Metacognition is not intention management, orchestration, compulsory evidence collection, or consciousness.

## Integration

- Read [SPEC.md](SPEC.md) once when implementing the host adapter.
- Load [SKILL.md](SKILL.md) only for the reflection call, not every chat turn.
- Validate the output against [reflection.schema.json](reflection.schema.json).
- Retrieve relevant lessons only when useful; the host retains ownership of permissions, scheduling, memory and inference.
- See [references.md](references.md) for scientific foundations and limitations.

Default: one periodic opportunity per agent every 24 hours, one model call at most, no call without new experience. No automatic task retries or changes to assigned intentions.

First intended use: existing agent runtimes with persistent activity history. No SDK, MCP server, database or model dependency is required by this pack.
