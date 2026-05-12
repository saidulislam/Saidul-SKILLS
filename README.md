# Saidul-SKILLS

A personal collection of Claude Code configurations and behavioral patterns.

## Contents

**CLAUDE.md** — Workflow and behavioral rules for Claude Code sessions. Covers planning, subagent strategy, verification, memory integration, cross-session continuity, autonomous bug fixing, conflict resolution between rules, and core principles.

## Usage

Copy `CLAUDE.md` into the root of any project. Claude Code auto-loads it at the start of each session in that directory.

The file references two conventions Claude Code will create on demand:

- `tasks/current.md` — in-flight work state for cross-session continuity
- `tasks/archive/` — completed work history
