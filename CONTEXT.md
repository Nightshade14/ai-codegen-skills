# Skills

A collection of agent skills loaded by Codex and Claude Code. Skills are organized into buckets under `skills/` and packaged through the Codex and Claude plugin manifests.

## Language

**Skill**:
A reusable instruction bundle with a `SKILL.md` entrypoint and optional supporting files.

**Bucket**:
A top-level grouping under `skills/`, such as `engineering/` or `productivity/`, used to organize related skills.

**Plugin manifest**:
The metadata file that exposes skills to a host tool. Codex uses `.codex-plugin/plugin.json`; Claude Code uses `.claude-plugin/plugin.json`.

## Relationships

- A **Bucket** contains many **Skills**
- A **Skill** has one `SKILL.md` entrypoint
- A **Plugin manifest** advertises the active skills for its host tool
