# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

Marketing Skills for kinaia.app — 41 marketing skills across 12 categories. Each skill is a standalone `SKILL.md` that encodes a proven marketing framework as an AI-readable prompt. No code, no build system, no tests.

Based on [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) by Corey Haines.

## Structure

```
<skill-name>/SKILL.md
```

41 skills, each a top-level directory.

## SKILL.md Format

Every skill follows this structure:

```yaml
---
name: kebab-case-id
description: "What the skill does. Use when..."
metadata:
  version: X.Y.Z
---

# Title

## Before Starting / Instructions / Output / Notes
```

Key conventions:
- `description` in frontmatter serves as the auto-load trigger and is the canonical description used in README.md
- Written as persona instructions ("You are an expert performance marketer...")
- Most skills check for product-marketing context first: "If product marketing context has been provided in this conversation, use it before asking questions."

## Editing Skills

- Keep frontmatter `description` and README.md skill table in sync — they should contain the same text
- Skills are standalone — no cross-file imports or dependencies between skills
- Maintain the persona/instruction tone, not documentation tone
- The product-marketing context check line is standardized across 40+ skills — keep it consistent

## Key Constraint

This repo targets a webview environment (Microsoft 365 add-in). Do not introduce CLI commands, MCP references, local filesystem operations, or shell scripts into any skill content.
