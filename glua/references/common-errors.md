# Common GLua Errors

Map the console error to the cause before editing. Most GLua errors are realm
mistakes, nil access, or syntax slips.

## `Attempt to call global '?' (a nil value)`

Function does not exist in this state.
- Defined in the other realm (server-only function called on client or vice versa) — check the member's Realm in `references/`.
- Called on the wrong object type (`:SteamID()` on a Vector).
- The function definition errored earlier, so it never got assigned.
- Misspelled or wrong name — verify against the reference, not memory.
- `hook.Add` with prefixed event name (`"GM:PlayerSay"`) silently never fires; pass the bare event name.

## `Attempt to perform arithmetic on global '?' (a nil value)`

- Local/global defined later in the code or in another scope.
- Misspelled variable name.
- Value never arrived over `net` (read order/types mismatch).

## `Attempt to perform arithmetic on '?' (a type value)`

- Arithmetic on a string or table (`2 + "x"`); coerce with `tonumber` or fix the type.

## `Attempt to index global 'varname' (a nil value)`

- Variable is nil: defined in another realm, defined later, misspelled, or a reference lost after reload.
- `self` is nil because a dot was used instead of a colon (`ENT.Think` vs `ENT:Think`).

## `Malformed number near 'number'`

- `1.2.3`, `2f`, an IP address written as a number, `5x` instead of `5 * x`, or `..` touching a number without a space.

## `Unexpected symbol near 'symbol'`

- Syntax error: missing `then`, unclosed bracket, wrong operator.

## `'symbol1' expected near 'symbol2'`

- Unclosed bracket/parenthesis/function before EOF, too many `end`, `==` instead of `=`, missing comma in a table, trailing comma in a call argument list.

## `Couldn't include file 'file' - File not found (<nowhere>)`

- File does not exist, is empty, or was added while the server was live.
- Client file was not `AddCSLuaFile`'d on the server.
- Path is wrong relative to `lua/`.

## Realm and lifecycle errors to expect

- `IsValid` failed / entity `NULL`: entity removed, player disconnected, or panel closed after an async delay. Guard stored references before use.
- `Tried to use a NULL entity`: stored entity reference used without `IsValid` check.
- `attempt to call method '...' (a nil value)`: calling an API that exists only in another realm, or calling the wrong class's method.
- Hook returns: returning `false` from a hook sometimes blocks every other addon/default logic. Return nothing unless you intend to override.
- `net` mismatch: `net.Receive` reads fewer/more values than were written, or in a different order/types. Errors appear as broken values or "not enough data".
- `timer.Create` name collision overwrites an existing timer; use namespaced unique names.
- `hook.Add` ID collision silently replaces another hook on the same event.

## Debugging order

1. Read the exact error line and the first error in the console, not the cascade.
2. Determine the realm of the failing file and of the called API.
3. Check the reference entry for the exact name, arguments, return type, realm, and notes/warnings/bugs.
4. Verify the data reached this state (was it sent over `net` or set as a NetworkVar?).
5. Fix the root cause; never mask it with `pcall` or a broad `IsValid` guard.
