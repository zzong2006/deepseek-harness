# Agent Note: Grounded responses and an operations preset

Status: implemented

English | [中文](2026-08-27-grounded-operator-preset.zh.md)

## Problem

A full coding agent can turn a short status question into repository and host exploration even when its current prompt already contains the answer. A short follow-up can attach to an operational detail instead of the nearest user-visible subject, and a discovered script or stale log can become an unsupported claim about current configuration. Exact repeated-call detection does not cover this path because each exploratory call may use a different tool or argument.

The standard preset also presents mutation, planning, goal, delegation, and workflow tools to sessions that only need status checks and incident triage. Their presence increases prompt cost and gives the model actions unrelated to that narrower job.

## Decision

The shipped coding personas tell the model to answer from the conversation and runtime context when those inputs suffice, use tools for current or external state and explicit verification, resolve short follow-ups against the nearest user-visible referent, ask one brief question when material ambiguity remains, and separate observed current state, historical artifacts, and inference. They state that a file or script proves its existence rather than its active use and direct the model to stop investigating once the evidence answers the request.

The shipped `operator` preset retains global MCP tools and contributes only the platform shell, filesystem search, Web search, human interaction, job control, workspace instructions, and context compaction. It contributes no file mutation, planning, goal, delegation, workflow, or self-modification tool. The preset remains subject to the host's sandbox and approval policy.

No numeric turn or tool-call budget is added. Legitimate debugging depth remains unconstrained; the change improves the model's decision criteria and capability selection without cancelling work or hiding tools during an active turn.

Structured operational fields remain the MCP server's responsibility. The Harness MCP client already preserves `structuredContent`; this decision does not parse provider-specific flat text or infer fields in the client.

## Alternatives considered

**A hard turn or tool-call budget.** Rejected because legitimate investigations vary widely in depth. A global threshold would trade one form of over-exploration for truncated debugging and model-dependent recovery behavior.

**Model replacement alone.** Rejected because the preset still controls the information and capabilities every configured model receives. A stronger model may improve judgment, but the product should state the current-versus-historical evidence rule and offer a capability set matched to operations work.

**Special-case short phrases such as “which model.”** Rejected because phrase routing is language-specific and does not address the general referent and evidence problem.

**Parse BrainCloud output in the MCP client.** Rejected because the MCP server owns its operational fields and the generic client already carries structured results without knowing provider-specific concepts.

## Testing

The assembled Web composition test mounts the real shipped preset roster, pins the `operator` tool set, verifies that both `standard` and `operator` carry the evidence rule, confirms operator compaction, and rejects mutation, goal, delegation, and workflow tools from the operator view. Documentation checks cover the shipped preset metadata and bilingual reference.

## Consequences

Short questions have a direct-answer path and operations sessions can avoid unrelated coding capabilities without a runtime budget. The prompt grows by a small fixed section for full agents, and persona guidance remains advisory: model quality still determines whether a response follows it. Operational MCP servers must return accurate text or structured fields; the Harness does not repair ambiguous provider output.
