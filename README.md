# Schematext

A human-readable, plain-text format for electronic schematic diagrams,
optimized for collaboration over text-only channels: email, chat, IRC,
source control, and agentic tools.

## Goal

A specification document (`schematext-spec.txt`) that is **eminently
human-comprehensible** while simultaneously being suitable for direct inclusion
in an LLM conversation -- potentially as part of a system prompt -- enabling
AI-assisted schematic design and review with no special UI support.

## Sub-goal: Token efficiency

Minimize the number of tokens required by the specification document without
compromising quality or coverage. Make it as practical as possible to include
the full specification in conversations with token-based LLMs.

## Sub-sub-goal: LLM benchmark

Schematext serves as a benchmark for evolving language model capability. As of
Feb 2026, it is **particularly difficult** for models to:

- Reconstruct a coherent 2D spatial structure from a token stream that contains
  significant, semantically meaningful whitespace
- Re-emit a modified version of that structure while preserving alignment,
  centering conventions, and wire connectivity
- Maintain diagram/netlist consistency across edits

Note that it is possible for many models to emit SVG schematics, but more
often than not, spatial-reasoning limits lead to broken wires, bizarre symbols
for common components, and just general weirdness.

At least with plain text, humans visually scan and scratch out a diagram with
nothing more than a text editor.

The ability of a model to correctly parse, reason about, and regenerate
Schematext diagrams is a meaningful signal of its spatial and structural
reasoning capability.

## Files

| File | Description |
|------|-------------|
| `schematext-spec.txt` | The format specification (current version) |
| `schematext-examples.txt` | Worked circuit examples demonstrating the format |
| `SKILL.md` | Skill source — the prompt and generation guidelines |
| `schematext.skill` | Packaged skill (ZIP of SKILL.md + spec), ready to install |

## Using the Skill

`schematext.skill` is a [Claude Code](https://claude.ai/claude-code) skill — a
packaged context bundle that teaches Claude how to generate, read, and validate
Schematext diagrams.

**Install:**

```bash
unzip schematext.skill -d ~/.claude/skills/
```

This creates `~/.claude/skills/schematext/` containing the skill prompt and a
bundled copy of the spec.

**Use:**

Once installed, the skill auto-triggers in Claude Code whenever you ask about
electronic circuits in text form — "draw this circuit", "sketch a schematic",
"ASCII diagram for...", etc. You can also invoke it explicitly with `/schematext`.

The skill instructs Claude to work netlist-first, count columns carefully, and
follow the contact rule — the failure modes that trip up most models on spatial
text tasks.

## Format Overview

Schematext documents use ASCII/Unicode box-drawing characters to represent
circuit topology in a fixed-width text environment. Each document consists of a
`SYSTEM` block showing high-level connectivity, followed by detailed sub-block
sections. Every section includes a diagram, a `KEY` section for component
values, optional `NOTES`, and an optional `NETLIST` for redundant connectivity
verification.

See `schematext-spec.txt` for the complete specification.

If you have suggestions or bug reports, please file them on GitHub.
