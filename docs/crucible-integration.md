# Integrating into Coop Crucible - for SunRunner

This doc is written for **SunRunner**, author of Coop Crucible, who knows
the Crucible codebase intimately. It outlines what'd be involved in
upstreaming this scenario-layer extension directly into Crucible (instead
of having every map ship its own copy of the scripts).

If you're not SunRunner and you don't have Crucible's source, this doc
will be confusing - the other docs in this repo are aimed at general
modders.

## What this layer does

Three subsystems that work today as a sibling-script extension on top of
Crucible, layered onto specific Cú Chulainn-style maps via filename-match
scenario scripts:

1. **Team-wide opener vote** - 21-boon pool, 3-card XAML picker, vote
   tally, applied team-wide. Fires at 10s, before your first
   per-player `NewBoons` at 15s.
2. **Bridge ambush events** - defender-crossing-bridge detection, raid
   spawn at side-objective markers, stacking enemy buff, popup. Map
   author opts in by placing `bridge1`/`bridge2`/`bridge3` markers.
3. **Debug heartbeat + pcall hardening** - minute-by-minute event cue,
   per-defender squad counts, error counters. Standalone diagnostic
   tooling.

All three reuse Crucible's helpers heavily: `isMeleeInf`/`isRangedInf`/`isCav`,
`Network_CallEvent`, `WonderUnits`, `Wonder`, the XAML `selectionXaml`
template, `Cardinal_ConvertTypeToSquadBlueprint`, `Modify_WeaponDamage`/
`Modify_WeaponRange`/`Modify_EntityMaxHealth`/`Modify_EntityCost`, your
modifier-string vocabulary (`health_maximum_modifier`,
`speed_maximum_modifier`, `resource_entity_cost_*`,
`resource_entity_harvest_rate_*`).

## Why upstream

- **Discoverability** - players who subscribe to Crucible would get the
  team-vote layer automatically; map authors wouldn't need to package
  the scripts in every map
- **Maintenance** - one canonical copy lives with Crucible; engine API
  drift / cardinal updates get fixed once
- **Bridge events become a standard map feature** - any crafted map can
  opt in by placing `bridge*` markers, same way `posKeep*`, `so*`,
  `cav*` work today
- **Diagnostic surface** for late-game crashes (the 27-min one PinkyEyes
  has been reporting) - DEBUG_MODE flag + heartbeat would help isolate
  whether crashes are in Crucible, in third-party tuning packs, or in
  scenarios

## Cost & risk

- ~1500 lines of Lua added across 3 files (none modify your existing code)
- Patch to `winconditions/main.scar`: 2 imports + 2-line schedule adjustment
- mod.io version bump; subscribers get the feature on update
- Risk: existing maps continue to work unchanged (the team vote and
  bridge events are both opt-in by marker placement)

## File placement proposal

Drop into Crucible's existing folder structure:

```
data/scar/
├── boons/
│   ├── boons.scar              (existing)
│   ├── boonsystem.scar         (existing)
│   ├── buttons.scar            (existing)
│   ├── teamBoons.scar          (NEW - team-boon pool + apply + scanner)
│   └── teamBoonVote.scar       (NEW - XAML panel + vote tally)
├── gameplay/
│   ├── functions.scar          (existing)
│   ├── units.scar              (existing)
│   └── bridgeEvents.scar       (NEW - bridge scanner + raid spawn)
└── winconditions/
    └── main.scar               (1 patch - see below)
```

Naming convention follows your existing `boons/` and `gameplay/` split.

## `main.scar` patch

Two imports + reschedule the `NewBoons` opening tick. Everything else
upstreams without touching your code:

```lua
-- After the existing boon imports (around your current line 26)
import("boons/teamBoons.scar")
import("boons/teamBoonVote.scar")
import("gameplay/bridgeEvents.scar")

-- In Mod_Start(), replace the existing per-player picker schedule
-- (lines ~120-127) with:

-- Team-wide opener vote at 10s; resolves by 40s.
Rule_AddOneShot(function() startTeamBoonVote(nothing) end, 10)

-- Bridge ambush scanner registers at 14s (idempotent, no-op if no
-- bridgeN markers placed in the scenario).
Rule_AddOneShot(ensureBridgeEventsRegistered, 14)

-- Debug heartbeat (gated by DEBUG_MODE flag inside teamBoons.scar)
Rule_AddOneShot(ensureHeartbeatRegistered, 12)

-- Per-player NewBoons -- first one pushed from 15s -> 45s to clear
-- the team-vote panel.
for _, t in pairs({45, 599, 1199, 1799, 2399, 2999}) do
    Rule_AddOneShot(xboxNotification1, t - 10)
    Rule_AddOneShot(xboxNotification2, t - 5)
    Rule_AddOneShot(NewBoons, t)
end
```

That single schedule change is the only invasive edit. The team-vote
panel fires 10s in, resolves at 40s, and your first per-player pick at
45s feels like it was always meant to land just after the team opener.

If you'd rather keep the first NewBoons at 15s (to preserve existing
pacing for non-crafted maps), the team vote can be gated to crafted
maps only - pattern:

```lua
if crafted then
    Rule_AddOneShot(function() startTeamBoonVote(nothing) end, 10)
end
-- ...keep your existing 15s NewBoons schedule unchanged
```

## What reuses your code directly

These don't need duplication - the new files just call your existing
helpers:

| Helper | Used by |
|---|---|
| `isMeleeInf` / `isRangedInf` / `isCav` (functions.scar:145-159) | GE_BuildItemComplete handler in teamBoons.scar |
| `meleeInf` / `rangedInf` / `cav` filter tables | `SGroup_Filter` calls in boon apply funcs |
| `Network_CallEvent` / `Network_RegisterEvent` | Team vote click sync |
| `UI_CreateCommand` / `UI_AddChild` / `UI_SetDataContext` | XAML panel registration |
| `Cardinal_ConvertTypeToSquadBlueprint` | Bridge raid wave's civ-aware unit lookup |
| `BP_GetSquadBlueprint` for rogue champions | Bridge raid wave's elite leaders |
| `WonderUnits` SGroup | Wave deploy + Giant Nest of Bees spawn |
| `Wonder` EGroup | Bridge raid's `Cmd_AttackMove` target |
| Modifier-string vocabulary | All boon apply funcs |
| `nothing` (top-level no-op) | UI event-cue click callbacks |

I don't redefine any of these. If you rename or refactor any of them,
the team-boon code breaks the same way Crucible's own code would.

## What's net-new infrastructure

In `teamBoons.scar`:

- `teamBoon_unitMods[pid] = { meleeDamage, archerRange, rangedDamage,
  cavDamage, allMilDamage, villagerDamage }` - per-player flag table read
  by a new `GE_BuildItemComplete` handler (`teamBoon_onBuildItemComplete`).
  Registers alongside your existing `onBuildItemComplete`; both fire.
- `teamBoon_buffsTick()` - 5s scanner that drives Hold The Line,
  Berserker Pact, and United Front (per-squad permanent buffs once
  squad meets a predicate)
- `teamBoon_onEntityKilled(context)` - `GE_EntityKilled` handler for
  Bounty Hunter's keep-bounty system
- `teamBoon_heartbeat()` - 60s diagnostic ping (gated by `DEBUG_MODE`)

In `teamBoonVote.scar`:

- `teamSelectionData` / `teamSelectionXaml` - a parallel data context
  and XAML element (registered under name `teamSelectionButton`, won't
  collide with your `selectionButton`)
- `teamSelectionFunction(parameter)` - named click handler
- `teamVoteEvent(playerID, data)` - network event, registered lazily
  inside `startTeamBoonVote` (cardinal.scar load timing trap; see notes)

In `bridgeEvents.scar`:

- `BRIDGE_MARKERS = {"bridge1", "bridge2", "bridge3"}` - new marker
  convention; map author opts in by placing them
- `bridgeEvents_tick()` - 2s scanner, one-trigger-per-tick to handle
  overlapping detection radii
- Wave spawning at `so1`..`so4` markers via your existing convention

## Where the integration would surface in your existing files

If you want it tightly integrated rather than as standalone files:

- **`boons.scar`** - the team boon list could merge into your `boons`
  table with a `teamWide = true` flag, and `prepareBoon` could skip
  entries with that flag (since team-wides are picked via a separate
  panel). Or keep them in a parallel `teamBoons` table - that's how I
  built it.
- **`buttons.scar`** - the new XAML panel function could live next to
  `createSelectionButton`. It's essentially the same XAML with the
  reroll/close buttons stripped and a different element name.
- **`boonsystem.scar`** - the GE handlers could be additional branches
  in your existing `onBuildItemComplete` / `onEntityKilled` instead of
  separate registrations. Cleaner but more invasive.

I built it as parallel infrastructure (separate handlers, separate XAML)
because that minimizes the diff against your code. If you'd rather have
fewer registrations and tighter coupling, the merge is mechanical.

## Marker conventions added

Extends your spec:

| Marker | Required? | Used by |
|---|---|---|
| `bridge1` / `bridge2` / `bridge3` | Optional | Bridge ambush triggers |
| `posAbbey` / `posKeep*` / `so*` / `trader*` / `ship*` / `cav*` | Existing | (unchanged from your spec) |

The bridge system uses `so*` as spawn locations, so it pairs naturally
with your existing side-objective markers. Maps without bridge markers
work exactly as today.

## Notes on the tricky bits

The codebase has a handful of gotchas - flagging the non-obvious ones
so review goes faster:

- **`Network_RegisterEvent`** is deferred. At scenario-script load
  time, `cardinal.scar` hasn't run yet and `Network_RegisterEvent` is
  nil. We call it lazily inside `startTeamBoonVote` after the 10s wait.
  If this lives inside Crucible (loaded by `main.scar`), this becomes
  unnecessary - you can register at top-level.
- **Anonymous closures are rejected** as engine callbacks (`Rule_*`,
  `Rule_AddGlobalEvent`, `UI_CreateEventCueClickable` last arg,
  `UI_CreateCommand` target). Every callback in this code is a named
  top-level global. Same constraint as your existing patterns.
- **`Player_GetID` not relied on for keying.** Player handles from
  `World_GetPlayerAt` and the `context.player` in event handlers
  sometimes differ as Lua values for the same player. The GE handler
  has a direct lookup with iteration fallback: try `mods[context.player]`
  first, then iterate via `==` if that misses.
- **Squad-vs-entity blueprints.**
  `Player_SetEntityProductionAvailability` works on buildings (your
  Wonder example) but silently no-ops on units; we needed
  `Player_SetSquadProductionAvailability` with squad BPs. Rather than
  enumerate per-civ unit BPs, the lockout boons use cost-inflation
  (×10.99) as a soft lockout. Mentioning this in case you have a
  cleaner way to enumerate possible squad blueprints - I couldn't find
  one in the SCAR API.
- **Damage / range are per-squad, not Modifier_Create properties.** All
  boons that buff damage or range use your `GE_BuildItemComplete`
  pattern: store a multiplier in `teamBoon_unitMods[pid]`, apply
  `Modify_WeaponDamage` / `Modify_WeaponRange` per-squad on each
  spawn. Mirrors your Eagle / InfDamage / RanDamage / CavDamage handlers.
- **The XAML panel** is cloned from your `createSelectionButton` (PC
  variant) with the reroll, close, and Xbox-NoSelection arrow buttons
  removed. The card structure and bindings are identical. The element
  name is `teamSelectionButton` so it coexists with your
  `selectionButton`.

## Cú Chulainn-specific bits that should NOT upstream

A few pieces are map-specific and should stay in scenario scripts even
if the rest upstreams:

- **The `Cú Chulainn.scar` entry script** - that's the
  per-scenario `Scar_AddInit` registration. If team boons + bridge
  events are wired into your `Mod_Start`, the entry script becomes
  unnecessary for any Crucible-compatible map.
- **Marker placement** - each map author still places their own
  `bridge*` markers (or not, opting out).

Everything else (the 21 boons, the XAML, the GE handlers, the bridge
scanner, the diagnostics) is map-agnostic and would benefit every
Crucible match.

## Suggested rollout

If you do want to upstream:

1. **Cherry-pick what you want** - the three subsystems are independent.
   You could take just the team vote, just the bridge events, just the
   diagnostics, or all three.
2. **Diff against your existing files** - the `main.scar` patch is the
   only invasive change. Three import lines + one schedule rewrite.
3. **Beta-test on a Crucible test branch** - the scripts are
   pcall-hardened, so failures show as red `DBG ERROR ...` event cues
   instead of fatal SCAR errors. Means you can ship the beta and watch
   for diagnostic surface in player logs.

Happy to walk through any specific piece on Discord, or send PRs against
your project layout if you'd prefer that flow over copy-paste.

- [TeedleDee](https://github.com/...)
