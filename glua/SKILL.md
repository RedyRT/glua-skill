---
name: glua
description: Use when writing, reviewing, refactoring, or debugging Garry's Mod Lua (GLua) code, addons, gamemodes, SWEPs, scripted entities (ENT/SENT), derma/VGUI panels, hooks, `net` messages, NetworkVars, or when checking GMod API signatures, realms (client/server/menu), enums, or asset paths. Covers GLua style and best practices, realm separation, addon structure and packaging, hooks, networking, performance, and common errors.
---

# GLua — Garry's Mod Lua coding skill

GLua is Lua 5.1 (LuaJIT) plus GMod's API and three execution realms. Write code
that belongs to the right realm, uses verified API signatures, follows the
project's GLua style rules, and is safe on the server.

## Non-negotiable rules

1. **Never guess a signature, realm, enum value, hook name, or panel method.**
   The exact answer is in `references/`. Open the file and read the entry before
   writing the call. Near-misses are everywhere: `Entity:GetPhysicsObject` vs
   `GetPhysicsObjectNum`, `net.WriteInt` vs `net.WriteUInt`, `SetNWInt` vs
   `SetNW2Int`. Recall is not reliable.
2. **Decide the realm before writing the call.** A member has one or more
   realms (Server / Client / Menu / Shared). Calling client-only API on the
   server (or server-only API on the client) errors or silently no-ops.
3. **Server is authoritative.** Never trust client-sent data, never perform
   permission/ownership/currency/damage decisions on the client.
4. **Match existing code first.** If a project already uses a convention or
   architecture, follow it. These rules are the default for new code and
   reviews; consistency beats preference.
5. **Read the exact reference entry** — including its Note / Warning / Bug
   callouts (engine bugs, prediction caveats, singleplayer quirks).
6. **Verify before finishing** against the checklist at the bottom of this file.

## Workflow

1. **Realm first.** What machine must this code run on — server, client, or
   shared file loaded into both? Decide the file's realm before writing code;
   split realm-specific logic into separate files instead of scattering
   `if SERVER` / `if CLIENT` through shared code.
2. **Identify the API type.** Global function, class colon-method, library
   dot-function, panel method, hook override, or enum constant — then open the
   matching reference file under `references/`.
3. **Check the entry**: exact name, arguments, returns, realm, and notes.
4. **Wire realms correctly**: `AddCSLuaFile` + `include`, `net` messages,
   NetworkVars, hooks. Follow the addon structure rules.
5. **Apply the style and practice rules** below.
6. **Run the checklist** and remove anything unverified.

## Reference map — read, don't recall

All paths are relative to this skill directory.

| You need… | Open |
|---|---|
| A global (`Vector`, `IsValid`, `ents.Create`, `Material`, `print`…) | `references/globals.md`, `references/globals-2.md` |
| An object method (`Entity:`, `Player:`, `Vector:`, `IMaterial:`…) | `references/classes/<Class>.md` (index: `references/classes/README.md`) |
| A library function (`net.*`, `render.*`, `surface.*`, `util.*`, `hook.*`, `string.*`, `timer.*`…) | `references/libraries/<lib>.md` (index: `references/libraries/README.md`) |
| A VGUI/derma panel and its methods (`DFrame`, `DButton`, `DScrollPanel`…) | `references/panels/<Panel>.md` (index: `references/panels/README.md`) |
| A hook or override (`GM:PlayerSpawn`, `ENT:Think`, `SWEP:PrimaryAttack`, `PANEL:Paint`) | `references/hooks/<NS>.md` (index: `references/hooks/README.md`) |
| An enum constant (`KEY_*`, `ACT_*`, `FCVAR_*`, `MASK_*`, `DOCK`, `SOLID_*`…) | `references/enums/<FAMILY>.md` (index: `references/enums/README.md`) |
| Built-in icon / flag material paths, engine sounds | `references/assets/` |
| Realms, net, NetworkVars, ENT/SWEP/GM/Derma skeletons, gotchas | `references/guide.md` |
| Full style guide with good/bad examples | `references/style-guide.md` |
| Compact rule summary in Lua form | `references/style-rules.lua` |
| Compliant / violating full examples | `references/example-good.lua`, `references/example-bad.lua` |
| State/realm details and engine-loaded file lists | `references/realms.md` |
| Addon folder layout, `addon.json`, autorun, autoloader | `references/addon-structure.md` |
| Console error → cause → fix | `references/common-errors.md` |
| API category index | `references/api-index.md` |

If the bundled data does not cover something (e.g. a struct field table), say
so and consult the official wiki — do **not** construct guessed wiki URLs. Use
the wiki search (`https://wiki.facepunch.com/gmod`) or search engine, then read
the result. If a bundled entry conflicts with newer wiki content, trust the wiki
link inside the entry.

## Realms

| Realm | Global | Runs on | Examples |
|---|---|---|---|
| **Server** | `SERVER == true` | the server | spawning/removing entities, damage, AI, gamelogic, permissions |
| **Client** | `CLIENT == true` | each player's game | rendering, HUD, VGUI/derma, input, local sounds |
| **Menu** | `MENU_DLL == true` | main menu, no map | menu/server-browser UI; rarely touched by addons |

- `CLIENT` and `SERVER` are mutually exclusive at runtime.
- **"Shared" is not a realm.** It means a file loaded into *both* the server
  state and every client state — the code runs twice with separate variables.
  `if SERVER and CLIENT then` is always false.
- `AddCSLuaFile(path)` (server) queues a file for client download.
  `include(path)` runs the file in the current state. Clients get
  `Couldn't include file` if the server never `AddCSLuaFile`'d it.
- `lua/autorun/*.lua` is shared; `lua/autorun/server/*.lua` server;
  `lua/autorun/client/*.lua` client. Entity/weapon `init.lua` is server,
  `cl_init.lua` client, `shared.lua` loaded into both by the entity's own files.
- `sv_` / `sh_` / `cl_` prefixes are convention; actual realm is decided by
  where the file is `include`d.
- **Never** write `if SERVER then return end` at the top of a file — place the
  file in the right realm instead.
- **Never** `AddCSLuaFile` server-only files — it leaks source to clients.
- Client-only libraries: `render`, `surface`, `cam`, `vgui`, `draw`, `mesh`,
  `markup`, most `input.*`, all `Panel:` methods, `Derma*`. Server-only:
  `ents.Create`, `util.AddNetworkString`, authoritative state changes. Shared:
  `hook`, `net`, `math`, `string`, `table`, `timer`, `util` (individual members
  may still be restricted — check the reference).
- Menu state lacks game globals and cannot use `net` with client/server.

## Addon structure and packaging

- One addon folder per addon; all Lua lives under `lua/`. Namespace your files
  (`lua/myaddon/...`) because the VFS merges all mounted addons.
- **Exactly one autorun file per addon**, uniquely named (e.g.
  `lua/autorun/myaddon_init.lua`). Shared `lua/autorun/init.lua` collides
  between addons. The autorun only bootstraps: `AddCSLuaFile` + `include`.
- Keep files inside your own uniquely named folder. When integrating with
  another addon, write only your own uniquely named file into its module folder.
- `addon.json` at the addon root for Workshop packing: `title`, `type`
  (`gamemode`/`map`/`weapon`/`vehicle`/`npc`/`entity`/`tool`/`effects`/`model`/
  `servercontent`), up to 2 `tags`, `ignore` globs.
- Path bases: `include`/`AddCSLuaFile` relative to `lua/`; `Material()` relative
  to `materials/`; `EmitSound()` relative to `sound/`; `file.Read(..., "DATA")`
  reads `garrysmod/data/` (not shipped). `data_static/` is read-only shipped data.
- Avoid megafiles — split into logical modules. `references/addon-structure.md`
  has the full tree and a recursive autoloader.

## Language and style

Full good/bad examples: `references/style-guide.md`. Rules are mandatory for
new code; stay consistent when editing existing code.

### Formatting

- Indent with **tabs** (4-space tab stop). Never spaces.
- One extra indentation level is allowed to visually group paired calls
  (`cam_Start3D`/`cam_End3D`, `render.PushRenderTarget`/`PopRenderTarget`).
- Spaces around binary operators: `a + b`, never `a+b`.
- No spaces inside parentheses: `(3 * myFunc())`; empty `myFunc()` stays tight.
- No spaces inside square brackets: `tab[5]`, `tab[5 * 3]`.
- Prefer compact curly braces `{5, {}}` (preference, not requirement — StyLua
  rewrites them to `{ 5, {} }`; both occur in conforming code).
- One space after commas: `myFunc(10, {3, 5})`.
- Single space after `--` and before inline comments: `-- comment`,
  `local a = 3 -- comment`.
- Lines ~110 chars soft target, **120 hard limit**, comments included.
- Multiline tables and calls: elements on their own lines indented once, closing
  bracket on its own line. Trailing comma in multiline tables (keep it); **no**
  trailing comma in call argument lists (syntax error).

### Newlines

- Never more than 1 consecutive blank line.
- Separate top-level blocks with one blank line. No restating header comments
  (e.g. `-- Think`).
- Inside a function body: never more than 1 blank line between statements.
- One newline before `return` unless the block is a single line. Exception:
  consecutive early-return guard clauses need no blank lines between them and
  the final return.
- Split code into manageable chunks with single blank lines.

### GLua specifics

- No GMod operators (`&&`, `||`, `!`, `!=`). Use `and`, `or`, `not`, `~=`.
- No GMod comments (`/* */`, `//`). Use `--` and `--[[ ]]`.
- `continue` is fine for simple filters in plain loops; it is error-prone
  inside `repeat-until` — prefer a plain loop there.
- **Hook return semantics:** return a value only when you intend to override or
  block default behaviour. Otherwise return nothing. Returning `false` blocks
  the hook for every other addon and the game's default logic.
- **Detours:** always call the original; consider backwards compatibility and
  unintended consequences when detouring public APIs.

### Naming

- Locals and local functions: `camelCase`.
- Constants: `SCREAMING_SNAKE` — values treated as fixed by design (literals,
  configuration, read-only lookup tables, cached read-only objects). Applies to
  globals too: `MAX_PLAYERS = 32`. Mutable state (counters, accumulators) is not
  a constant.
- Globals: `PascalCase` for mutable values (namespace tables, config, counters).
  Prefer one namespace global per addon embedding the org name
  (`ValvePrinters = ValvePrinters or {}`), soft cap 5, all addon data inside it.
  Keep state file-local (`local`) unless another file needs it; a module return
  is preferred for sharing. `local function` for file-internal helpers.
- Methods and library functions: `PascalCase` added to classes/libraries
  (`function classTable:SetHealth(amount)`, `function someLib.ResolveFilter(f)`).
- Table keys accessed with dot notation: only `a-z A-Z 0-9 . _`, not starting
  with a digit. Bracket-only keys (`t["my-value"]`) and array indices are free.
- Throwaway values: `_` (`for _, ply in ipairs(...)`).
- Hook identifiers and custom `hook.Run` events: `orgName/productName/eventPurpose`
  — namespaced paths with slashes and hyphens; **do not** include the event name
  (`orgName/productName/on-disconnect` is wrong; `.../cleanup-props` is right).
- Net message names: same namespaced style, e.g. `gmod.one/myaddon/player-count`.

### General

- Double quotes only; escape inner quotes with `\`. For strings with many
  quotes/newlines use long brackets `[[...]]`. Never single quotes.
- No redundant parentheses around conditions; keep them where they clarify
  operator precedence.
- Explicit comparisons (`x == false`, `x ~= true`) are recommended when the
  value is guaranteed boolean (`IsValid`, `ply:Alive()`); `not x` is idiomatic
  and required-ish for nil checks (`not x` catches nil, `x == false` does not).
  Stay consistent.
- Return early instead of nesting. Keep nesting depth ≤ 3; split into small
  helper functions if needed.
- Pull magic numbers in logic (conditions, arithmetic) into named variables.
  Configuration data grouped in named config tables/constants is not magic.
- Write complex expressions as multiple named steps.
- Complex Lua patterns: build with `table.concat` across lines at file scope —
  never inside a hot loop. Long bracket strings break on whitespace; don't use
  them for patterns.
- Never use semicolons.
- Use existing constants (`math.pi`) over literals.
- Long conditions: prefer flat early returns for expensive checks; when splitting
  across lines, put operators at the start of each line.
- Numbers: `0.5` not `.5`; `420` not `00420`; `0.2` not `0.200`.
- `print` varargs instead of concatenation: `print("Health:", ply:Health())`.
  Use `string.format` for precision/alignment/mid-string values.
- Don't call `tostring` on numbers being concatenated (already coerced).

### Comments

- Comments are an exception, not a default. Add one only where code cannot
  explain itself (non-obvious logic, workarounds, external constraints).
- Never add comments that restate the code (`-- set player`) or section-label
  noise. AI-generated code tends to over-comment — don't.

## Hooks and overrides

- `hook.Add("EventName", "unique_id", fn)` uses the **bare** event name. The
  reference lists gamemode hooks as `GM:PlayerSay` because that is the
  method-override form; `hook.Add("GM:PlayerSay", ...)` silently never fires.
- Inside a gamemode, override with `function GM:PlayerSay(...)`.
- Object hooks (`ENT:Think`, `SWEP:PrimaryAttack`, `PANEL:Paint`,
  `NEXTBOT:*`, `EFFECT:*`, `TOOL:*`, `PLAYER:*`, `DRIVE:*`) are methods on your
  table, not `hook.Add` events. They receive `self`.
- The hook ID is a unique string (or entity/table for auto-cleanup). Reusing an
  ID on the same event replaces the previous hook. Namespace IDs.
- Return values override/block per-hook behaviour (documented per event). Return
  `nil`/nothing to let other hooks and default logic continue.
- Avoid doing heavy or per-frame work in `Think`/`Move`; use timers or events.
- Never write net messages or DataTable/NWVar writes in per-frame hooks.

## Networking and state sync

- Register message names server-side, once, at init:
  `util.AddNetworkString("myaddon/event")` — never inside hooks or loops.
- Writers and readers must match in **order, type, and bit width**. `len` in
  `net.Receive(name, function(len, ply) end)` lets you validate payload size.
- Prefer typed writers: `net.WriteUInt`, `net.WriteInt`, `net.WriteFloat`,
  `net.WriteBool`, `net.WriteString`, `net.WriteEntity`, `net.WriteVector`,
  `net.WriteAngle`. Avoid `net.WriteType` / `net.WriteTable` (expensive) for
  normal traffic.
- Floats lose precision — use `WriteDouble` or fixed-point `WriteUInt` for
  money/IDs. Choose minimal bit widths.
- Send references/keys, not data the client already has; never send data the
  client doesn't use.
- **Validate everything server-side**: sender (`ply`), types, ranges, ownership,
  cooldowns/rate limits. A client can send arbitrary payloads.
- Debounce client-side input before `net.SendToServer()`. Rate-limit
  player-triggered messages server-side (per-player cooldown).
- Never use `SendLua`/`BroadcastLua`; prefer `net` over `umsg` (deprecated).
- Prefer `net` over NWVars. Use NWVars only for state read every frame where a
  net message is impractical; update on change, never per frame.
- NWVars: avoid the experimental `GetNW2*`/`SetNW2*` family entirely (GmodStore
  disallows it, may change without notice). Use stable typed variants:
  `GetNWInt`/`SetNWInt`, `GetNWBool`/`SetNWBool`, `GetNWString`/`SetNWString`,
  `GetNWFloat`, `GetNWEntity`, `GetNWAngle`, `GetNWVector`. There is no generic
  `SetNWVar` — typed by design.
- NetworkVars (`self:NetworkVar(...)` in `SetupDataTables`) auto-generate
  `Get*`/`Set*` accessors and replicate server→client. Slot numbers unique per
  type; allowed types: `Int`, `Float`, `Bool`, `String`, `Entity`, `Vector`,
  `Angle`. Server sets, client reads.
- Deprecated APIs to avoid in new code: `umsg` (use `net`), `self.Owner`
  (use `GetOwner()`), `self.Weapon` in SWEPs (self is the weapon).

## Objects: ENT / SWEP / GM / Derma

Full patterns with code: `references/guide.md` sections 4–7.

- **ENT** (`lua/entities/ent_x/`): `shared.lua` sets `ENT.Type`, `ENT.Base`,
  `ENT.PrintName`, `ENT.Spawnable`, `SetupDataTables`; `init.lua` (server)
  `AddCSLuaFile("shared.lua")`, `AddCSLuaFile("cl_init.lua")`,
  `include("shared.lua")`, then `Initialize`, `Think`, `Use`, `OnRemove`;
  `cl_init.lua` (client) `include("shared.lua")`, `Draw`.
- **SWEP** (`lua/weapons/weapon_x/`): `shared.lua` sets `SWEP.Base`,
  `PrintName`, `Spawnable`, `Slot`, models, `Primary`/`Secondary` tables;
  `init.lua` includes it and defines `Initialize`, `PrimaryAttack`,
  `SecondaryAttack`, `Reload`; `cl_init.lua` includes `shared.lua`. Predicted
  SWEP methods run on both client (prediction) and server — avoid double side
  effects and read per-hook prediction notes.
- **Gamemode** (`gamemodes/x/gamemode/`): `shared.lua` (`GM.Name`, `DeriveGamemode`),
  `init.lua` (`AddCSLuaFile("cl_init.lua")`, `AddCSLuaFile("shared.lua")`,
  `include("shared.lua")`, server hooks), `cl_init.lua` (`include("shared.lua")`,
  client rendering hooks).
- **Derma** (client only): `vgui.Create("DFrame"/"DButton"/"DPanel", parent)`,
  `Dock`, `MakePopup`, `Paint`/`DoClick` overrides. Cache fonts/materials once;
  recreate on `GM:OnScreenSizeChanged`; scale with `ScrW()`/`ScrH()` — no
  hardcoded pixel sizes for major elements.
- **SENT/ENTITY touch & collision**: `StartTouch`, `Touch`, `PhysicsCollide`,
  `EndTouch` are `ENTITY:` methods, not `hook.Add` events. Never remove entities
  or modify PhysObj inside touch/collision callbacks — use
  `SafeRemoveEntityDelayed` / defer.

## Performance

- Cache objects (`Color`, `Material`, `Vector`, `Angle`) once at file scope —
  never construct them per frame in `DrawHUD`, `Think`, or render loops.
- Localize hot globals at the top of hot files (`local IsValid = IsValid`,
  `local RealTime = RealTime`). Profile first; LuaJIT caps upvalues at 60 —
  don't localize everything blindly.
- Iteration: `ipairs` / numeric `for i = 1, #t` is ~4x faster than `pairs` on
  sequential numeric tables. Use keyed lookup tables (`{admin = true}`) instead
  of `table.HasValue` scans.
- Never loop `player.GetAll()` / `ents.GetAll()` in `Think` hooks — use
  `player.Iterator()` / `ents.Iterator()` (behaves like `ipairs`:
  `for _, ply in player.Iterator() do`) or cache the list and refresh on
  spawn/disconnect.
- Cap tables that grow with unbounded input (logs, caches), implicitly by player
  count or explicitly with a max size.
- Add a `DistToSqr` distance check before world-space (3d2d) drawing, plus
  visibility check (`CamIsVisible`) where it matters.
- Use `CurTime()` for gameplay timers (shared, prediction-aware);
  `RealTime()`/`SysTime()` for wall-clock/UI/profiling.

## Safety, errors, and lifecycle

- Avoid unnecessary `IsValid`: only guard where an entity/panel can actually
  become invalid (stored references, delayed timers, async callbacks, net data).
  In guaranteed-valid contexts (`PlayerInitialSpawn`, synchronous `net.Receive`
  sender before yielding, freshly created entity) a redundant check is noise.
  `IsValid(nil)` is safely false.
- Validate data state and permissions before risky operations.
- **Do not wrap code in `pcall` by default.** A Lua error doesn't crash GMod —
  it logs and aborts the current call. Use `pcall` only where completion must be
  guaranteed (a loop where one failing item must not abort the rest, a risky
  step followed by mandatory cleanup, parsing untrusted input, calling optional
  third-party callbacks). Always report caught errors via `ErrorNoHalt`/
  `ErrorNoHaltWithStack`; never swallow them. `ProtectedCall(func, ...)` when a
  success flag is enough and the error should still print.
- Prefer stable APIs over experimental ones.
- Scale UI and handle `GM:OnScreenSizeChanged`; recreate fonts/materials there.
- Credit borrowed code (author + permission for commercial use).
- Run tools: GLuaLint (`configs/glualint.json`) and StyLua
  (`configs/stylua.toml`; do **not** set `syntax`, GLua only parses in default
  `All` mode). `configs/.vscode/settings.json` wires both.

## Common mistakes to reject

| Mistake | Fix |
|---|---|
| `hook.Add("GM:PlayerSay", ...)` | `hook.Add("PlayerSay", ...)` |
| `if SERVER and CLIENT then` | Impossible; split realm files or use `if SERVER then ... else ... end` |
| `if SERVER then return end` at top of shared file | Move file to `autorun/server/` or a server include |
| Client-only API called on server | Check Realm in `references/`; move to client file |
| `net.WriteType`/`WriteTable` for normal data | Typed writers; match read order/width |
| Client decides damage/price/ownership | Authoritative server validation in `net.Receive` |
| `SetNW2*`/`GetNW2*` | Typed `SetNW*`/`GetNW*` or `net` |
| Unchecked `net.Receive` payload | Validate `len`, types, ranges, sender, cooldown |
| `pcall` around everything | Only where completion is guaranteed; log errors |
| Over-commenting / header comments | Only non-obvious logic; no restating code |
| `IsValid` on everything | Only where lifetime isn't guaranteed |
| Removing entity in touch/collision hook | `SafeRemoveEntityDelayed` |
| Per-frame `Color`/`Material`/`Vector` allocation | Cache at file scope |
| `for _, ply in player.GetAll()` in Think | `player.Iterator()` / cache list |
| Global `function Foo()` helpers | `local function`; namespace global only when shared |

## Checklist — verify before finishing

- [ ] Tab indentation; no space-indented blocks
- [ ] No spaces inside parens/square brackets; compact braces preferred
- [ ] Double quotes only; no GMod operators (`&&`, `||`, `!`, `!=`) or comments (`//`, `/* */`)
- [ ] `continue` only in plain loops (not `repeat-until`)
- [ ] Locals camelCase; constants SCREAMING_SNAKE; globals PascalCase; `_` for throwaways
- [ ] Hook/net identifiers namespaced `org/product/name`, no event name inside
- [ ] No semicolons; no redundant parens; no magic numbers in logic
- [ ] Lines ≤ 120 chars (soft target 110), comments included
- [ ] Comments only where code cannot explain itself
- [ ] No unnecessary `IsValid` checks; no default `pcall` wrapping
- [ ] One autorun file, uniquely named, bootstrap only; files in own unique folder
- [ ] No `if SERVER then return end` at top of shared files; correct `AddCSLuaFile`/`include` wiring
- [ ] No server-only files sent to clients; no client-only API on server
- [ ] Net names registered server-side at init; typed writers; reads match writes; sender validated; rate-limited
- [ ] No `umsg`, `self.Owner`, `self.Weapon` in SWEPs, no NW2 family
- [ ] Hooks return nothing unless blocking; detours call original; object hooks are methods
- [ ] Nesting ≤ 3; early returns; no per-frame allocations or full-entity loops
- [ ] Safety: `SafeRemoveEntityDelayed` in touch/collision hooks; state validated
- [ ] APIs verified against `references/` — no guessed signatures, realms, enums, hooks, or panel methods
