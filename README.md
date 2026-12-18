# GLua Skill

An AI-agent skill for Garry's Mod Lua (GLua) development: style and best practices,
the realm model (server/client/menu), addon structure, hooks, `net`/NWVar,
ENT/SWEP/gamemode/Derma patterns, performance, safety, common errors, and a bundled
API reference with exact signatures and realms.

## Installation

Copy the `glua` folder into your agent's skills directory:

```bash
# universal (OpenCode, Codex, Cursor, Gemini CLI, Copilot, Pi)
cp -r glua ~/.agents/skills/glua

# Claude Code
cp -r glua ~/.claude/skills/glua
```

Windows: `%USERPROFILE%\.agents\skills\glua` (PowerShell: `Copy-Item -Recurse glua "$env:USERPROFILE\.agents\skills\glua"`).

After installation the skill is picked up automatically on GLua tasks; you can also
invoke it explicitly: "Load the glua skill".

## Structure

- `glua/SKILL.md` — main guide and checklist.
- `glua/references/guide.md` — in-depth guide to realms, networking, ENT/SWEP/GM/Derma.
- `glua/references/style-guide.md` — full style guide with good/bad examples.
- `glua/references/realms.md`, `addon-structure.md`, `common-errors.md` — how GMod works and error diagnosis.
- `glua/references/{classes,libraries,panels,hooks,enums,assets}` + `globals*.md` — API reference.
- `glua/configs/` — GLuaLint, StyLua, and VS Code configs.
- `glua/licenses/` — licenses and attribution.

## Sources and Licenses

Based on:

- [Be1zebub/GLua-Best-Practices](https://github.com/Be1zebub/GLua-Best-Practices) (GPL-3.0) — style and practices.
- [lzmjlrt/gmod-addon-maker](https://github.com/dvcrn/openclaw-skills-marketplace/tree/main/plugins/lzmjlrt--gmod-addon-maker/skills/gmod-addon-maker) — addon structure and error diagnosis.
- [Alleexxi/glua-claude-skill](https://github.com/Alleexxi/glua-claude-skill) (MIT; API data derived from the [Garry's Mod Wiki](https://wiki.facepunch.com/gmod/)) — realm model, guide, and API reference.

License texts and NOTICE are in `glua/licenses/`.
