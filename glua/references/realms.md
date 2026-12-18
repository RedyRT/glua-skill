# Lua States / Realms

Garry's Mod runs Lua in separate states called realms. Each state has its own
globals and memory; states cannot call each other's functions or read each
other's variables. They communicate only indirectly: `net` messages, NWVars /
NetworkVars, `file`, console commands, or engine effects.

## The three states

| Realm | Global | Runs on | What lives here |
|---|---|---|---|
| **Server** | `SERVER == true` | listen or dedicated server | authoritative gamestate: spawning/removing entities, damage, AI, inventory, permissions |
| **Client** | `CLIENT == true` | each connected player's game | rendering, HUD, VGUI/derma, input, local sounds, prediction |
| **Menu** | `MENU_DLL == true` (also `MENU`) | main menu, no map loaded | server browser, main menu UI. Addons rarely touch it; unsupported without overriding engine files |

- `CLIENT` and `SERVER` are mutually exclusive at runtime. A Lua state is either
  server, client, or menu — never both.
- **"Shared" is not a state.** It means a file is loaded into *both* the server
  state and every client state. The same code runs twice in two separate states
  with separate variables. `if SERVER and CLIENT then` is always false.
- Menu cannot talk to client/server through `net`; client and menu can share
  files via the `file` library.

## Engine-loaded files

Files listed below are included automatically by the engine. Everything else
must be `include`d from Lua. Paths are relative to `lua/`.

### Shared (`lua/autorun/*.lua`)
Runs on the server state and on every client state:
- `lua/includes/init.lua` (client and server)
- `lua/autorun/*.lua`
- Scripted entities/weapons shared files (`shared.lua`, top-level `lua/entities/*.lua`)
- Gamemode `shared.lua`

### Client (`lua/autorun/client/*.lua`)
- `lua/derma/init.lua`
- `lua/gamemodes/base/gamemode/cl_init.lua` (always loaded)
- `lua/autorun/client/*.lua`
- `lua/postprocess/*.lua`
- `lua/vgui/*.lua`
- `lua/matproxy/*.lua`
- `lua/skins/default.lua`
- `lua/gamemodes/<name>/gamemode/cl_init.lua`
- `lua/entities/*/cl_init.lua`, `lua/weapons/*/cl_init.lua`

### Server (`lua/autorun/server/*.lua`)
- `lua/gamemodes/base/gamemode/init.lua` (always loaded)
- `lua/autorun/server/*.lua`
- `lua/gamemodes/<name>/gamemode/init.lua`
- `lua/entities/*/init.lua`, `lua/weapons/*/init.lua`

### Menu
- `lua/includes/init_menu.lua`
- `lua/derma/init.lua`
- `lua/menu/menu.lua`
- `lua/vgui/*.lua`

## Getting code into each realm

The server decides which files clients receive:

```lua
-- SERVER
AddCSLuaFile("myaddon/sh_config.lua")  -- queue for download to clients
AddCSLuaFile("myaddon/cl_hud.lua")

include("myaddon/sh_config.lua")       -- runs in the CURRENT state (server here)
include("myaddon/sv_logic.lua")
```

```lua
-- CLIENT (file must already be AddCSLuaFile'd)
include("myaddon/sh_config.lua")
include("myaddon/cl_hud.lua")
```

- `AddCSLuaFile(path)` has effect only on the server. Without it, clients get
  `Couldn't include file ... File not found`.
- `AddCSLuaFile()` with no argument queues the current file.
- `include(path)` runs in the current realm. The `sv_` / `sh_` / `cl_` filename
  prefix is only a convention — placement in an `include` decides the realm.
- Never `AddCSLuaFile` server-only files: it leaks server source to clients.
- Never write `if SERVER then return end` at the top of a shared file. Put the
  file in a realm-specific folder or split it.
- Shared code that needs different behaviour per realm should be split into
  realm-specific files rather than full of `if SERVER` / `if CLIENT` branches.

## Where ambiguity bites

- A function missing on one side is usually a realm error, not a typo: check the
  member's Realm in `references/`.
- `render.*`, `surface.*`, `cam.*`, `vgui.*`, `draw.*`, `mesh.*`, `Derma*`,
  `input.*`, panel methods → client.
- `ents.Create`, `util.AddNetworkString`, `Player:Kill`, spawning, authoritative
  state changes → server.
- `hook.*`, `net.*`, `math.*`, `string.*`, `table.*`, `timer.*`, `util.*` → shared
  (but individual functions inside them can be realm-restricted).
- `CLIENT` and `SERVER` are still the source of truth for choosing the branch.
