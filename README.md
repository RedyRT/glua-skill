# GLua Skill

AI-agent skill для разработки на Garry's Mod Lua (GLua): стиль и best practices,
realm-модель (server/client/menu), структура аддонов, хуки, `net`/NWVar,
ENT/SWEP/гамемод/Derma, производительность, безопасность, частые ошибки и
встроенный API-справочник с точными сигнатурами и realm'ами.

## Установка

Скопировать папку `glua` в директорию скиллов агента:

```bash
# универсально (OpenCode, Codex, Cursor, Gemini CLI, Copilot, Pi)
cp -r glua ~/.agents/skills/glua

# Claude Code
cp -r glua ~/.claude/skills/glua
```

Windows: `%USERPROFILE%\.agents\skills\glua` (PowerShell: `Copy-Item -Recurse glua "$env:USERPROFILE\.agents\skills\glua"`).

После установки скилл подхватывается автоматически на задачах по GLua; при
необходимости указать явно: «Load the glua skill».

## Структура

- `glua/SKILL.md` — основной гайд и чеклист.
- `glua/references/guide.md` — углублённый гайд по realm'ам, сети, ENT/SWEP/GM/Derma.
- `glua/references/style-guide.md` — полный стайлгайд с примерами good/bad.
- `glua/references/realms.md`, `addon-structure.md`, `common-errors.md` — устройство GMod и разбор ошибок.
- `glua/references/{classes,libraries,panels,hooks,enums,assets}` + `globals*.md` — API-справочник.
- `glua/configs/` — конфиги GLuaLint, StyLua и VS Code.
- `glua/licenses/` — лицензии и атрибуция.

## Источники и лицензии

Основано на:

- [Be1zebub/GLua-Best-Practices](https://github.com/Be1zebub/GLua-Best-Practices) (GPL-3.0) — стиль и практики.
- [lzmjlrt/gmod-addon-maker](https://github.com/dvcrn/openclaw-skills-marketplace/tree/main/plugins/lzmjlrt--gmod-addon-maker/skills/gmod-addon-maker) — структура аддонов и разбор ошибок.
- [Alleexxi/glua-claude-skill](https://github.com/Alleexxi/glua-claude-skill) (MIT; API-данные производны от [Garry's Mod Wiki](https://wiki.facepunch.com/gmod/)) — realm-модель, guide и API-справочник.

Тексты лицензий и NOTICE — в `glua/licenses/`.
