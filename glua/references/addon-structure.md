# Garry's Mod Addon Structure

`garrysmod/` sits next to the game's executable (`hl2.exe` / `gmod.exe`). Each
addon is a folder in `garrysmod/addons/<addon>/`; a Workshop addon is the same
tree packed into a `.gma` by `gmad`. The addon's top-level folders mount into
the game's shared virtual filesystem, so contents merge with the game and other
addons — namespace your own Lua files to avoid collisions.

All folders are optional; create only what the addon needs.

## Conventional layout

```
garrysmod/addons/myaddon/
  addon.json                      -- Workshop metadata (gmad/gmpublish)
  lua/                            -- mounts to the lua/ search path
    autorun/myaddon_init.lua      -- shared bootstrap (exactly ONE per addon)
    autorun/server/myaddon_sv.lua -- optional server-only autorun
    autorun/client/myaddon_cl.lua -- optional client-only autorun
    myaddon/sh_config.lua         -- your namespaced files
    myaddon/sv_logic.lua
    myaddon/cl_hud.lua
    entities/ent_myprop/{init,cl_init,shared}.lua   -- auto-loaded SENT
    weapons/weapon_mygun/{init,cl_init,shared}.lua  -- auto-loaded SWEP
    effects/eff_myfx/init.lua     -- auto-loaded client effect
    vgui/dmy_panel.lua            -- auto-loaded derma registration
  materials/                      -- .vmt/.vtf/.png/.jpg -> Material("path")
    icon16/...  vgui/...
  models/                         -- .mdl/.vtx/.vvd/.phy
  sound/                          -- .wav/.mp3/.ogg -> EmitSound("path")
  resource/
    fonts/myfont.ttf              -- custom fonts
    localization/en/myaddon.properties
  gamemodes/mygamemode/gamemode/  -- gamemode: init.lua, cl_init.lua, shared.lua
  maps/  particles/  scenes/  scripts/
```

Path rules:
- `include` / `AddCSLuaFile` paths are relative to `lua/`.
- `Material("icon16/x.png")` is relative to `materials/`.
- `EmitSound("npc/x.wav")` is relative to `sound/`.
- `file.Read("myaddon/save.txt", "DATA")` uses writable `garrysmod/data/`
  (server-side storage, not shipped in the addon). `data_static/` is read-only
  shipped data.

## Autorun rules

- `lua/autorun/*.lua` loads on server and every client (shared).
- `lua/autorun/server/*.lua` loads server-only.
- `lua/autorun/client/*.lua` loads client-only.
- Exactly **one** autorun file per addon, with a unique filename (several addons
  sharing `lua/autorun/init.lua` collide — the virtual filesystem loads only one).
- The autorun file should only bootstrap: `AddCSLuaFile` + `include`. Keep logic
  in your namespaced folder under `lua/<youraddon>/`.
- When extending another addon, write only your own uniquely named file into its
  module folder; never edit its files.

## Bootstrap example

```lua
-- lua/autorun/myaddon_init.lua (shared)
if SERVER then
	AddCSLuaFile()
	AddCSLuaFile("myaddon/sh_config.lua")
	AddCSLuaFile("myaddon/cl_hud.lua")
	include("myaddon/sh_config.lua")
	include("myaddon/sv_logic.lua")
elseif CLIENT then
	include("myaddon/sh_config.lua")
	include("myaddon/cl_hud.lua")
end
```

## Convention-based autoloader (optional)

Instead of a hand-written include list, walk your namespaced folder and route
files by their prefix (`sv_` server, `sh_` shared, `cl_` client). This is the
practical reason the prefixes matter. Drop the `print`s in production and decide
what unprefixed files should do (usually skip or treat as shared).

```lua
-- lua/autorun/myaddon_loader.lua (shared)
local rootDirectory = "myaddon"

local function AddFile(fileName, directory)
	local prefix = string.lower(string.Left(fileName, 3))

	if SERVER and prefix == "sv_" then
		include(directory .. fileName)
	elseif prefix == "sh_" then
		if SERVER then AddCSLuaFile(directory .. fileName) end
		include(directory .. fileName)
	elseif prefix == "cl_" then
		if SERVER then
			AddCSLuaFile(directory .. fileName)
		elseif CLIENT then
			include(directory .. fileName)
		end
	end
end

local function IncludeDir(directory)
	directory = directory .. "/"
	local files, directories = file.Find(directory .. "*", "LUA")

	for _, fileName in ipairs(files) do
		if string.EndsWith(fileName, ".lua") then
			AddFile(fileName, directory)
		end
	end

	for _, subdirectory in ipairs(directories) do
		IncludeDir(directory .. subdirectory)
	end
end

IncludeDir(rootDirectory)
```

## `addon.json`

Lives at the addon root; read by `gmad` / `gmpublish` when packing for the
Workshop (ignored when the loose folder is mounted for development, but
conventional to include):

```json
{
	"title": "My Addon",
	"type": "tool",
	"tags": ["fun", "build"],
	"ignore": ["*.psd", "*.vcproj", ".git/*", "*.md"]
}
```

- `type` is exactly one of: `gamemode`, `map`, `weapon`, `vehicle`, `npc`,
  `entity`, `tool`, `effects`, `model`, `servercontent`.
- `tags` — up to 2 Workshop tags.
- `ignore` — glob patterns excluded from the `.gma`.

Legacy addons used `addon.txt` / `info.txt`; modern GMod uses `addon.json`.

## Scripted entities, weapons, effects

- `lua/entities/<class>/init.lua` (server), `cl_init.lua` (client),
  `shared.lua` (both). `init.lua` must `AddCSLuaFile("shared.lua")` and
  `AddCSLuaFile("cl_init.lua")` and `include("shared.lua")`; `cl_init.lua`
  `include("shared.lua")`.
- `lua/weapons/<class>/` same three files. `cl_init.lua` typically
  `include("shared.lua")`.
- `lua/effects/<class>/init.lua` — client effect.
- `lua/vgui/<name>.lua` — derma panel definitions.

Realm loading details and file lists live in `realms.md`.
