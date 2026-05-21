# Troubleshooting

Every nontrivial issue we hit while building this, with the fix. If your
boon "should be working" but isn't, scan here first.

## Diagnostics

### Where to look

1. **`warnings.log`** at
   `%USERPROFILE%\Documents\My Games\Age of Empires IV\warnings.log`
   - Engine-level errors land here
   - `*FATAL SCAR ERROR:` lines give you the file, line number, and Lua
     call stack
2. **In-game event cues** - your only real-time debugging surface
   - `print()` does NOT write to `warnings.log` from scenario scripts
   - Use `UI_CreateEventCueClickable(-1, 30, 0, 30, "DBG: ...", ...)`
     to surface state at runtime

### Common patterns to grep

In `warnings.log`:

| Search | Means |
|---|---|
| `FATAL SCAR ERROR` | A real error - copy the file/line/message |
| `attempt to call a nil value` | A global the script expects is missing (usually a Crucible global called before cardinal.scar loaded) |
| `LoadWinCondition: - [winconditions\main] succeeded` | Crucible's win condition loaded |
| `Loading step: [Scenario Lua System]` | Your scenario script attached |

## Specific issues we hit (and fixed)

### "Game won't load past the loading screen"

`warnings.log` will have a `FATAL SCAR ERROR`. Most likely cause: a top-level
statement in `teamBoonVote.scar` or your entry script references a Crucible
global before cardinal.scar has loaded.

We hit this with `Network_RegisterEvent("teamVoteEvent")` at file top-level -
the function doesn't exist yet at scenario-script load time.

**Fix:** never reference Crucible globals at the top level. Put them inside
functions invoked after the boon-vote start (10s in).

### "Invalid parameter 1 (signed int, received table)" in UI_CreateEventCueClickable

The first arg to `UI_CreateEventCueClickable` is the recipient player. It
must be a signed int (`-1` for broadcast, or a player ID). Passing a
player handle (userdata) crashes.

**Fix:** use `-1` (broadcast to all) for almost everything. Crucible's
own code does the same - it never addresses cues to specific players via
the first param. For per-player visibility, gate via Game_GetLocalPlayer()
inside the cue handler instead.

### "Can't use an unnamed function as a callback"

AOE4 SCAR rejects anonymous closures wherever the engine expects a callback.
Affects:

- `UI_CreateEventCueClickable(..., callback)`
- `Rule_AddInterval(callback, seconds)`
- `Rule_AddOneShot(callback, delay)`
- `Rule_AddGlobalEvent(callback, event)`
- `UI_CreateCommand("name")` - the name must reference a global function

**Fix:** always declare callbacks as named globals.

```lua
-- BAD
Rule_AddOneShot(function() doStuff() end, 10)

-- GOOD
function deferredDoStuff() doStuff() end
Rule_AddOneShot(deferredDoStuff, 10)
```

### Boon applies (TEAM BOON: X cue fires) but nothing visible happens

Most likely:

1. **Wrong modifier string** - only the verified strings in
   [adding-boons.md](adding-boons.md#verified-modifier-string-reference)
   actually do anything. Unknown strings silently no-op.
2. **Damage or range buff** - `Modifier_Create` doesn't expose persistent
   modifiers for these. You need the GE_BuildItemComplete hook approach.
   See adding-boons.md example 4.
3. **Apply ran but for 0 defenders** - `defenderIDs()` returned empty.
   Use a debug cue to verify the list length.

### `defenderIDs()` returns 0 players

We hit this when keying off `team1`. Turned out Crucible's `team1` global
isn't reliably visible at the scenario-script level. The fix is to iterate
via `World_GetPlayerCount + Player_IsHuman`, which is what `defenderIDs()`
now does:

```lua
local function defenderIDs()
    local out = {}
    for i = 1, World_GetPlayerCount() do      -- 1-based; AOE4 errors on 0
        local p = World_GetPlayerAt(i)
        if Player_IsHuman(p) then
            table.insert(out, p)
        end
    end
    return out
end
```

Note the 1-based iteration. We initially used 0-based (mirroring
`World_GetPossibleEntitiesBlueprint`) and got `Invalid player index -
indices start at 1 not 0`.

### `World_GetPlayerAt` returns a userdata, not a player ID int

The handle prints as `plyr_mt: 0x...`. It works as the first arg to:

- `Player_AddResource(handle, RT_X, N)` ✓
- `Modifier_ApplyToPlayer(modifier, handle, 0)` ✓
- `Player_GetRace(handle)` ✓
- `Player_IsHuman(handle)` ✓
- `Player_GetAllEntitiesFromType(handle, "type")` ✓
- Most other `Player_*` calls ✓

It does NOT work as the first arg to:

- `UI_CreateEventCueClickable(handle, ...)` ✗ - expects signed int

This is the only case we found where the engine is strict about int vs
handle.

### Production lockout doesn't actually block production

`Player_SetEntityProductionAvailability(pid, ebp, ITEM_REMOVED)` works
for buildings (Crucible uses it to disable Wonder production).
It does NOT work for units. Units are squads.
`Player_SetSquadProductionAvailability(pid, sbp, ITEM_REMOVED)` is the
correct API but needs a **squad** blueprint, not the entity blueprint
returned by `World_GetPossibleEntitiesBlueprint`.

The fix in this codebase: **soft lockout via cost multiplier** instead.
Multiply costs by 10x or 11x via `inflateCostForEBPs(pid, predicate, 10.99)`.
Units stay technically buildable but the price is prohibitive.

If you really need a hard lockout, you'd have to either:
- Hardcode per-civ unit squad BP names and look them up via
  `BP_GetSquadBlueprint("unit_archer_2_eng")` etc., or
- Find an API that enumerates possible squad blueprints (we did not
  find one in Crucible's codebase)

### `print()` output isn't in warnings.log

Confirmed by checking that Crucible's own `print("Number of boons:" ...)`
from `createBoons()` doesn't appear either. Apparently `print` from
scripts loaded under scenario context routes somewhere else (developer
console?) that isn't `warnings.log`.

**Workaround:** use event cues for live debugging. Yellow cue with
clearly-labeled `DBG:` prefix:

```lua
UI_CreateEventCueClickable(-1, 30, 0, 30,
    "DBG: " .. text, Loc_Empty(), "high_priority",
    "icons\\event_queue_high_priority_large", "",
    255, 255, 0, 255, ECV_Queue | ECV_Title, nothing)
```

### Lockout / GE hook works but doesn't apply to my unit

Add a debug cue inside `teamBoon_onBuildItemComplete` showing:

```lua
"fired applied=[...] mAR=" .. tostring(mods.archerRange)
    .. " isR=" .. tostring(isRangedInf(squad))
```

Two cases:
- `isR=true, mAR=nil` → flag never got stored. Check that your boon's
  apply function calls `setUnitMods(pid, { archerRange = N })`.
- `isR=false, mAR=N` → the squad isn't recognized as ranged.
  `isRangedInf` returns false for civ-specific units that aren't tagged
  with the standard squad type. Crucible's existing predicate
  (`functions.scar:153`) explicitly lists `scar_archer`,
  `scar_crossbowman`, `scar_handcannon` to catch civ variants. Extend
  the predicate if you find a unit that should match but doesn't.

### Boon UI shows "LOC: ..." prefix on titles

Cosmetic. AOE4 prepends `LOC:` to any plain string passed where it expects
a LocString. Production code should use `Loc_FormatText("$ID")` with a
proper locdb entry. For prototyping, the LOC: prefix is harmless.

**To fix:** add entries to your mod's `assets\locdb\<name>.locdb` (and
the matching `.csv` files), then reference them as `"$11270558"`-style
IDs. Crucible's `boons.scar` is full of examples.

### "Invalid player index - indices start at 1 not 0"

AOE4 player iteration is **1-based**, not 0-based. Use:

```lua
for i = 1, World_GetPlayerCount() do
    local p = World_GetPlayerAt(i)
    ...
end
```

(In contrast, `World_GetPossibleEntitiesBlueprint(race, i)` IS 0-based.
The inconsistency is in the engine, not your code.)

### Network event handler fires for the wrong player

Player handles returned by `World_GetPlayerAt` might not be `==` to the
handle in `context.player` for the same player, even though they refer to
the same player. This makes `teamBoon_unitMods[context.player]` lookups
unreliable.

**Fix (already in this codebase):** fall back to iteration if direct
lookup misses:

```lua
local mods = teamBoon_unitMods[context.player]
if not mods then
    for storedPid, m in pairs(teamBoon_unitMods) do
        if storedPid == context.player then
            mods = m
            break
        end
    end
end
```

If even iteration with `==` fails, consider keying by player slot index
or by `tostring(handle)`.

### XAML panel doesn't appear

- Check `warnings.log` for a "TeamBoon UI failed:" red cue (pcall safety
  net we added catches XAML parse errors and surfaces them)
- The XAML uses `pack://application:,,,ui/Resources/HUDResources.xaml`
  for styles - that's a vanilla AOE4 resource and should always be
  available, but a malformed binding can render the panel invisible

### Multiple scenarios using this library in the same lobby

You can't have two scenario scripts both registering `Rule_AddGlobalEvent`
for the same global event without conflicts. If you've forked this for
multiple maps, make sure the registration is idempotent (the
`_teamBoonBuildHookRegistered` flag prevents double-registration).

If you need different boon pools per scenario, define them in different
files (e.g., `myMapTeamBoons.scar`) and import only the one you need from
the scenario entry. The boon vote system itself is generic.

## Still stuck?

- Open an issue at the GitHub repo with `warnings.log` contents from the
  failing session
- Crucible itself is well-documented via SunRunner's Discord - many
  patterns we use here are documented there too
