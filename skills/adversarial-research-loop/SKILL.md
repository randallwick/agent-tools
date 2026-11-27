---
name: adversarial-research-loop
description: Use for high-scrutiny research where correctness depends on current, source-backed, or disputed facts; fast-moving technical compatibility questions; high-stakes decisions involving security, legal, financial, medical, production, live infrastructure, or strong user preferences; or when the user asks for adversarial research, hostile research, independent researchers, disputed-fact handling, or a reviewed research synthesis.
---

# Adversarial Research Loop

Use this skill to produce source-backed research that survives adversarial review. The output is a reviewed synthesis, not an implementation, unless the user separately asks for implementation after the research loop is complete.

## Core Rule

Do not accept a research answer just because it is plausible. Load-bearing claims must be decomposed, sourced, reviewed, and either accepted, disputed, downgraded, or rejected before synthesis.

## Quick Workflow

1. Define the research question and identify local facts, assumptions, constraints, non-goals, and high-risk areas.
2. Decompose the question into load-bearing subtopics or claims.
3. Assign research passes:
   - Use two independent researchers for high-risk, disputed, source-thin, current/fact-sensitive, or user-designated load-bearing claims.
   - Use one researcher for ordinary low-risk claims unless review finds weakness.
4. Require each researcher to provide primary sources where possible, dates or commits when relevant, explicit uncertainty, and claim-level evidence.
5. Send each subtopic result through adversarial review.
6. Mark a fact as disputed when two or more agents materially disagree on a load-bearing element, or when a reviewer identifies a contradiction that cannot be resolved from the current evidence.
7. Re-dispatch disputed or insufficiently supported facts for focused research.
8. Synthesize only accepted facts. Keep local facts, source-backed facts, plausible hypotheses, disputed facts, rejected facts, and implementation ideas separate.
9. Send the final synthesis through the final review gate before presenting it.

## Dispositions

Reviewer outputs use a disposition plus a derived decision. `REVISE` is never a disposition.

Disposition ladder, strongest approval to strongest rejection:

1. `APPROVE_ENTHUSIASTICALLY`: no material source, reasoning, scope, or safety weakness remains; rejection would be unreasonable.
2. `APPROVE_WITH_A_RAISED_EYEBROW`: acceptable; only minor caveats remain and none affect load-bearing claims.
3. `APPROVE_GRUDGINGLY_AFTER_TEA`: acceptable only for ordinary low-risk subtopic work; prose or organization is clumsy, but evidence and claim status are sound.
4. `APPROVE_BUT_HIDE_THE_CONFETTI`: acceptable only for draft or intermediate artifacts; substance passes but presentation must be cleaned before user-facing final output.
5. `CONCERNED_MURMURING`: at least one material concern likely fixable from existing evidence.
6. `SIDE_EYE_SOURCE_GAP`: a source, date, version, commit, or retrieval gap affects at least one claim.
7. `SUSPICIOUSLY_UNDERBAKED`: decomposition, comparison, uncertainty, or synthesis is incomplete enough to mislead downstream work.
8. `OBJECTION_FROM_THE_ARCHIVES`: contradicts local facts, prior source evidence, or a cited source without resolving the conflict.
9. `NOPE_WITH_FOOTNOTES`: rejected; required fixes are known and evidence-backed.
10. `REJECT_DECLARE_VENDETTA`: severe failure: unsafe, unsupported, misleading, fabricated, or directly violates user constraints.

Decision rule:

```text
decision = ACCEPT if disposition matches accept_filter
decision = REVISE otherwise
```

Default filters:

- Final review: `ONEOF{APPROVE_ENTHUSIASTICALLY}`.
- High-risk subtopic or dispute resolver: `ONEOF{APPROVE_ENTHUSIASTICALLY}`.
- Ordinary subtopic: `ONEOF{APPROVE_ENTHUSIASTICALLY, APPROVE_WITH_A_RAISED_EYEBROW}`.
- Draft formatting-only pass: `ONEOF{APPROVE_ENTHUSIASTICALLY, APPROVE_WITH_A_RAISED_EYEBROW, APPROVE_BUT_HIDE_THE_CONFETTI}`.

Every reviewer must return:

```text
disposition: <one ladder value>
decision: ACCEPT | REVISE
```

## Broker Mode

Use file-mediated broker mode when nested subagents are unavailable or when the main thread should avoid context pollution. Read [broker_contract.md](references/broker_contract.md) for the exact file layout, filenames, manifest, and fallback caveat.

If no independent subagent execution is available, include this exact caveat in the final report:

```text
Independent subagent execution was unavailable in this environment; broker-mode files were used as an audit trail, but independent review guarantees are reduced.
```

## Prompt Templates

Use [prompt_templates.md](references/prompt_templates.md) for principal researcher, subtopic researcher, adversarial reviewer, dispute resolver, synthesis writer, final reviewer, and broker request prompts.

## Agent Cards

Agent cards add traceability and controlled personality for researchers, reviewers, dispute resolvers, and sub-subs. Read [agent_cards.md](references/agent_cards.md) for the schema and default roster.

Card flavor never overrides user instructions, safety constraints, role prompts, source quality, evidence standards, or review outcomes. If token budget or task seriousness conflicts with card flavor, keep only the role and card name or omit the card entirely.

## Final Report Shape

Return:

- Research question and scope.
- Local facts.
- Source-backed facts.
- Plausible hypotheses.
- Disputed facts.
- Rejected or unsupported claims.
- Implementation ideas, clearly marked as ideas.
- Human-readable evidence table.
- Machine-readable evidence path or embedded JSONL when broker mode is used.
- Final review disposition and decision.

Machine-readable evidence uses the JSONL schema in [prompt_templates.md](references/prompt_templates.md).

## No-Mutation Rule

Research does not authorize mutation. Do not edit files, push branches, deploy, send messages, or dispatch implementation workers unless the user explicitly asks for that separate action.
