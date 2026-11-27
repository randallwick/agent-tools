# Broker Contract

Use broker mode when nested subagents are unavailable, when the main thread should avoid context pollution, or when the user wants an auditable research trail.

## Workspace

Default:

```text
/tmp/codex-adversarial-research/<utc-YYYYMMDDTHHMMSSZ>-<slug>/
```

Allowed override:

```text
<project>/.codex-research/<utc-YYYYMMDDTHHMMSSZ>-<slug>/
```

Use the project path only when the user asks to preserve artifacts with the project or `/tmp` is unsuitable. Do not commit broker artifacts unless explicitly requested.

## Layout

```text
requests/
responses/
reviews/
final/
evidence/
manifest.json
```

## Filenames

```text
requests/001-principal-plan.md
requests/010-subtopic-<slug>-r1.md
requests/011-subtopic-<slug>-r2.md
requests/020-review-<slug>-a.md
requests/021-review-<slug>-b.md
requests/030-dispute-<slug>.md
requests/090-final-review-a.md
requests/091-final-review-b.md
responses/010-subtopic-<slug>-r1.md
responses/011-subtopic-<slug>-r2.md
reviews/020-review-<slug>-a.md
reviews/021-review-<slug>-b.md
final/100-synthesis.md
final/101-final-review-a.md
final/102-final-review-b.md
evidence/claims.jsonl
```

## Request Files

Each request file must include:

- Role.
- Agent card id, if using cards.
- Task.
- Local facts.
- Source requirements.
- Constraints and non-goals.
- Required output path.
- Instruction to write exactly one response file.

## Response Files

Each response file must include:

- Summary.
- Claims table.
- Evidence table.
- Explicit uncertainty.
- Contradictions or disputed points.
- Follow-up needs.

## Manifest

```json
{
  "workspace": "",
  "created_at_utc": "",
  "question": "",
  "mode": "broker",
  "status": "planning|researching|reviewing|resolving|synthesizing|complete",
  "claims": [],
  "requests": [],
  "responses": [],
  "final_report": ""
}
```

## Capability Detection

If a subagent tool namespace is available, use it and identify the tool family in the broker notes.

If no independent subagent execution is available, use file-mediated prompts and responses in the main thread and include this exact caveat in the final report:

```text
Independent subagent execution was unavailable in this environment; broker-mode files were used as an audit trail, but independent review guarantees are reduced.
```

Do not assume a universal subagent API.
