# Course skills

The four Java course skills have one canonical home: `.agents/skills/java-*`.
That is the agent-neutral skills directory used by Codex and other agents that
follow the Agent Skills convention.

| Agent | Discovery path |
| --- | --- |
| OpenCode | `.opencode/skills/java-*` |
| Claude Code | `.claude/skills/java-*` |
| Codex | `.agents/skills/java-*` (also `.codex/skills/java-*` for older installs) |

Each native path is a symlink to the canonical directory. The shared topic-lookup
and interaction rules live in `.agents/course-reference.md`; every skill reads
`../../course-reference.md`, and each native agent root carries a symlink to it.

Edit only the canonical files. To support another agent, add symlinks in its
skills directory pointing at `.agents/skills/java-*`. Agents without native skill
discovery can read the canonical `SKILL.md` files directly.
