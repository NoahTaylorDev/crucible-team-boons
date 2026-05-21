# Architecture

How the team boon vote integrates with Coop Crucible without forking it.

## Two attachment points

AOE4 has **two independent script attachment points** that both fire when
you launch a match:

| Attachment | What loads | Selection |
|---|---|---|
| **Win condition (game mode)** | `winconditions/main.scar` + everything it imports (cardinal.scar, your win-condition's scripts) | Player selects "Coop Crucible" in the lobby |
| **Scenario (map)** | A `.scar` file in the scenario folder whose filename matches the `.scenario` base name | Auto-attached by filename - no menu setting toggles this |

**Both run in the same Lua state.** Globals set by one are visible to the
other. This is the linchpin: our scenario script can call Crucible's
globals (`isMeleeInf`, `Network_CallEvent`, `WonderUnits`, etc.) once
Crucible has finished loading them.

## Load order

From `warnings.log` during a real session:

```
Loading step: [Scenario Lua System]    <- scenario .scar loads here
Loading step: [Scar Init]              <- cardinal.scar / Mod_OnInit / Mod_Start run here
```

Critical observation: **the scenario script loads BEFORE cardinal.scar.**
This means any Crucible global referenced at file-load time (top-level
statements outside functions) will be `nil` and crash with
`attempt to call a nil value`.

The fix throughout this codebase: never reference Crucible globals at
load time. Defer everything to a function called via `Rule_AddOneShot`
after a short delay. The entry script does this:

```lua
function OnInit()
    Rule_AddOneShot(tryStartTeamBoonVote, 10)
end
Scar_AddInit(OnInit)
```

10 seconds is plenty for `Mod_Start` to complete on any normal map.

## File responsibilities

```
scenario_entry.scar    Schedules deferred init. Tiny - just import + Rule_AddOneShot.
teamBoons.scar         Boon table + apply functions + shared infrastructure:
                       GE_BuildItemComplete handler, GE_EntityKilled handler,
                       per-tick scanner, monk heal helper, debug heartbeat.
teamBoonVote.scar      XAML panel, vote state, network event, lifecycle.
bridgeEvents.scar      Bridge-crossing scanner + raid wave spawning + enemy buff.
```

### `teamBoons.scar`

The boon engine + shared scaffolding. Organized into sections:

**1. EBP predicates** - pure functions for classifying entity blueprints.
All exclude villagers as a defensive guard. Categories:
`isMeleeInfEBP`, `isRangedInfEBP`, `isCavEBP`, `isSiegeEBP`,
`isVillagerEBP`, `isMilitaryEBP`. Squad-level equivalents
(`isMeleeInf`, etc.) come from Crucible's `functions.scar`.

**2. Modifier helpers** - wrap Crucible's `Modifier_Create` /
`Modifier_ApplyToPlayer` with iteration over a race's possible entities:
- `modifyUnitTypeForPlayer(pid, typeStr, modString, multiplier)`
- `applyModifierToEBPs(pid, predicate, modString, multiplier)`
- `inflateCostForEBPs(pid, predicate, factor)` - soft lockout pattern
  (cost ×10.99 rather than hard production block, which requires squad
  BPs we don't have access to)

**3. GE_BuildItemComplete handler** - fires for every unit any player
trains. Reads per-player flags from `teamBoon_unitMods[pid]` and applies
per-squad `Modify_WeaponDamage` / `Modify_WeaponRange` as needed.
Supports flags: `meleeDamage`, `archerRange`, `rangedDamage`, `cavDamage`,
`allMilDamage`, `villagerDamage`. Adding a new flag = ~3 lines.

**4. Per-squad-flag scanner** - `teamBoon_buffsTick()` runs every 5s.
For each defender military squad, checks active conditions
(Hold The Line: near TC/keep; Berserker Pact: HP < 30%; United Front:
near ally) and applies a permanent buff if the squad qualifies for the
first time. Per-squad flag tables prevent re-application.

**5. GE_EntityKilled handler** - Bounty Hunter's payout system. Fires
when any entity dies; checks if it was an enemy keep; grants
+5000-per-resource to flagged defenders. Cue-broadcasts the payout.

**6. Monk heal buff** - applies modifier-based monk healing boost via
`Modifier_Create` with several candidate property strings (unverified).
Surfaces a debug cue showing how many monk EBPs the iteration found.

**7. Debug heartbeat** - `teamBoon_heartbeat()` runs every 60s when
`DEBUG_MODE = true`. Shows game time + per-defender squad counts +
cumulative error counters. The last heartbeat before a crash tells you
roughly when the game died.

**8. Boon table + grantTeamBoon[i] functions** - the data + behavior
for each of 21 boons.

### `bridgeEvents.scar`

The bridge-crossing ambush system. Standalone subsystem; doesn't depend
on team boons (and vice versa).

- `BRIDGE_MARKERS` - list of bridge marker names to scan
  (`bridge1`/`bridge2`/`bridge3`)
- `BRIDGE_SPAWN_MARKERS` - list of side-objective markers to spawn waves
  at (`so1`–`so4`)
- `BRIDGE_SPAWN_SPEC` - per-marker spec: `so1`/`so2` get spearman raids,
  `so3`/`so4` get cavalry raids. Edit to change which markers spawn what.
- `compositionFor(spec, seconds)` - returns the per-spot composition
  scaled by game time
- `scaleByPlayers(base)` - multiplies regulars by N (player count),
  champions by ceil(N/2), capped at `BRIDGE_PLAYER_SCALE_MAX`
- `safeConvertSBP(typeStr, playerHandle)` - pcall wrapper around
  `Cardinal_ConvertTypeToSquadBlueprint`, returns nil on failure
- `regularOrChampionSBP(typeStrList, fallbackChampionName, enemyPlayer)`
  - try several Cardinal type strings, fall back to a rogue champion BP
- `getWonderPosition()` - reads Crucible's global `Wonder` EGroup
  position, falls back to the `posAbbey` marker
- `commandWaveToAttackWonder(sg)` - `Cmd_AttackMove` the wave at the wonder
- `bridgeEvents_tick()` - 2s polling rule, scans each untriggered bridge,
  fires `triggerBridgeAmbush(name)` on the first defender unit in range

See [`bridge-events.md`](bridge-events.md) for player-facing details.

### `teamBoonVote.scar`

- Vote state globals (`teamVoteActive`, `teamVoteTally`, `teamVoters`, ...)
- `defenderIDs()` - iterates `World_GetPlayerCount + Player_IsHuman` to
  list defender player handles
- `teamSelectionXaml` - the centered card panel, cloned from Crucible's
  `selectionXaml` with the reroll/close buttons stripped
- `teamSelectionData` - the data context (bindings: `[visible]`,
  `[selectionCommand]`, `[candidate1..3]`)
- `teamSelectionFunction(parameter)` - the named click handler (AOE4 SCAR
  rejects anonymous closures as UI command callbacks)
- `teamVoteEvent(playerID, data)` - the network event handler
- `startTeamBoonVote(onComplete)` - opens the vote
- `closeTeamVote()` - resolves the winner, applies, hides the panel

## The XAML panel

Cloned from Crucible's `createSelectionButton` in `buttons.scar`. Same
`<Border>` + 3 `<Button Style="{StaticResource SecondaryCard}">` structure,
same `[selectionCommand]` and `[candidate1][icon|head|text]` bindings.
Differences:

- Added under a different UI element name (`teamSelectionButton` vs
  Crucible's `selectionButton`) - they coexist without collision
- Reroll button and close button removed - the team vote is forced
- No Xbox-controller variant; PC only
- Hardcoded "CHOOSE A TEAM BOON" title (not a LocString - see
  Troubleshooting for the "LOC:" prefix story)

## Network events

Vote clicks must be deterministic across all clients in multiplayer.
Pattern (same as Crucible's `selectionFunction`/`selectionEvent`):

1. Player clicks → XAML's `Command="{Binding [selectionCommand]}"` fires
2. The bound command is `UI_CreateCommand("teamSelectionFunction")`,
   so the engine calls global `teamSelectionFunction(parameter)`
3. `teamSelectionFunction` calls `Network_CallEvent("teamVoteEvent", parameter)`
4. The engine broadcasts to all clients
5. On every client, `teamVoteEvent(playerID, data)` runs in the simulated
   state and updates `teamVoteTally`

Vote tallies stay in sync because the same code runs on every client with
the same args.

## Per-player vs team-wide UI

Crucible's per-player picker shows different cards to different players.
Our team vote shows the **same** cards to all defenders (broadcast cues
via `UI_CreateEventCueClickable(-1, ...)`). When a defender clicks, we
hide their panel locally via:

```lua
if playerID == Game_GetLocalPlayer() then
    teamSelectionData.visible = false
    UI_SetDataContext("teamSelectionButton", teamSelectionData)
end
```

This is Crucible's own pattern (boonsystem.scar:160) for local-only UI
mutations: gate the data-context update behind a `Game_GetLocalPlayer()`
check so only the player who actually voted sees their panel close.

## Squad vs entity blueprints

A non-obvious limitation we hit: AOE4 has two parallel blueprint
namespaces:

- **Entity blueprints (EBPs)** - individual unit/building entities
- **Squad blueprints (SBPs)** - squad containers that hold entities

`World_GetPossibleEntitiesBlueprint` returns EBPs. Some APIs accept
either type (e.g., `Modifier_Create` with `MAT_EntityType`), but others
are strict:

- `Player_SetEntityProductionAvailability(pid, BP, state)` - works for
  buildings (Crucible uses it for the Wonder)
- `Player_SetSquadProductionAvailability(pid, BP, state)` - required for
  **unit** production blocks (Crucible uses it at boons.scar:894)

If you call the squad API with an entity BP, it accepts the call without
error but does nothing - production isn't gated. This bit us hard when
trying to implement the per-civ unit lockouts; we ended up using a soft
lockout (10.99× cost multiplier) instead.

## The "permanent buff once acquired" pattern

Three boons (Hold The Line, Berserker Pact, United Front) use the same
underlying pattern: scan every defender squad on a timer, check a
predicate, and apply a *permanent* one-shot buff if the predicate is
true and the squad hasn't been buffed yet.

Why one-shot permanent instead of dynamic toggle:
- `Modify_WeaponDamage` is **per-squad and not idempotent** - calling it
  twice multiplies the modifier (×1.30 then ×1.30 → ×1.69). Toggling
  on/off would compound forever.
- Removing the modifier requires `Modifier_RemoveAllFromSGroup`, which
  also strips beneficial modifiers (Crucible's Eagle / InfDamage chains
  hit this same constraint).
- "Once you've fought there / nearly died / fought with allies, you keep
  the buff" is also lore-friendly - "battle-hardened veterans" feels
  natural.

The scaffolding (in `teamBoons.scar`):

```lua
teamBoon_holdTheLineBuffed = {}  -- [squadID] = true after first buff
teamBoon_berserkBuffed     = {}
teamBoon_unitedFrontBuffed = {}

local function applyOnceBuff(squad, flagTable, damageMult, hpMult)
    local sid = Squad_GetID(squad)
    if not sid or flagTable[sid] then return end
    flagTable[sid] = true
    -- ... apply Modify_WeaponDamage / Modify_EntityMaxHealth once ...
end
```

The per-tick scanner (`teamBoon_buffsTick`) iterates every defender's
squad group, runs the predicates, and calls `applyOnceBuff` with the
right flag table for each active boon. Adding a new boon that follows
this pattern = ~10 lines (a new flag table + a predicate + an
`applyOnceBuff` call in the tick).

## Modifier strings (verified from Crucible's source)

The string passed to `Modifier_Create(MAT_EntityType, "...", ...)` matters
and isn't easy to discover. Crucible's source has the working values:

| Property | String |
|---|---|
| Max HP | `health_maximum_modifier` |
| Movement speed | `speed_maximum_modifier` |
| Resource cost | `resource_entity_cost_food/wood/gold/stone` |
| Gather rate | `resource_entity_harvest_rate_food/wood/gold/stone` |
| Carry capacity | `resource_carry_capacity_food/wood/gold/stone` |

Strings NOT exposed via `Modifier_Create` in Crucible - must be applied
per-squad via `Modify_WeaponDamage` / `Modify_WeaponRange` in a
`GE_BuildItemComplete` hook:

- Weapon damage (per hardpoint)
- Weapon range (per hardpoint)
- Sight radius (use `Modify_SightRadius` on existing entity groups)

## Why we don't fork Crucible

The whole stack is designed so the player only needs to subscribe to
Crucible normally; the team-vote layer rides on top via the scenario
script. Benefits:

- Crucible updates from SunRunner don't break our integration
  (we use only its public globals)
- Map mods stay independently publishable
- No license/attribution friction
