# Adversarial Review Loop

Strict artifact review gate for handoffs, plans, prompts, PR summaries, and delegation artifacts.

## Usage

Use when an artifact must be adversarially checked before being dispatched, executed, or presented as ready.

## Install Targets

- Codex: installed into `$CODEX_HOME/skills` or `~/.codex/skills`
- Claude Code: installed into `$CLAUDE_HOME/skills` or `~/.claude/skills`

## Validation

Run:

```sh
agent-tools validate
```

The validator checks required skill files, frontmatter, referenced local paths, manifest metadata, and generated distribution wrappers.

## Maintenance

Keep the canonical source in this directory. Regenerate wrappers with:

```sh
agent-tools generate marketplace
```
