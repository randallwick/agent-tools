# Adversarial Research Loop

High-scrutiny research workflow for current, disputed, high-risk, or source-sensitive questions.

## Usage

Use when correctness depends on decomposed claims, primary sources, independent review, and explicit handling of disputed or unsupported facts.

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
