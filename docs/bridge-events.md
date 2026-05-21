# Bridge Events

The bridge ambush system is a map-dependent feature: it only activates if
your scenario has the `bridge*` markers placed. If they're absent, the
scanner runs but does nothing.

## What it does

When the first defender unit crosses a bridge:

1. **Spawns a raid wave** at every side-objective marker (`so1`..`so4`)
2. **Applies a stacking enemy buff** (+10% HP and +10% damage on the
   enemy's military, persistent for the rest of the match)
3. **Shows a red high-priority popup** to all defenders announcing the
   event, the wave composition, and the buff
4. **Marches the wave on the Wonder** via `Cmd_AttackMove`

Each of `bridge1`/`bridge2`/`bridge3` triggers exactly once per game.

## Required markers

Place these in your scenario editor (any SCAR-marker type works - the
scripts only read the position by name):

| Marker | Purpose |
|---|---|
| `bridge1` | First bridge - mid-bridge position |
| `bridge2` | Second bridge |
| `bridge3` | Third bridge |
| `so1` `so2` | Spawn locations for spearman raids (Crucible's side-objective markers) |
| `so3` `so4` | Spawn locations for cavalry raids |

The `so*` markers should already exist if your map follows Crucible's
crafted-map spec. The bridge mod uses them for ambush spawn points.

## Wave composition

The wave that spawns at each `so*` marker depends on the marker name (so1/so2
get spearmen, so3/so4 get cavalry) and the current game time:

| Game time | so1 / so2 (spearman) | so3 / so4 (cavalry) |
|---|---|---|
| < 10 min | 5 spearman + 1 spearman champion | 4 horseman + 1 horseman champion |
| 10-20 min | 7 spearman + 1 spearman champion | 6 horseman + 1 horseman champion |
| 20-30 min | 9 spearman + 2 spearman champions | 8 horseman + 2 horseman champions |
| 30+ min | 12 spearman + 2 spearman champions + 1 ram | 10 horseman + 2 horseman champions + 1 ram |

Champion units are Crucible's existing rogue-faction
`unit_*_champion_rogue` blueprints - civ-independent, guaranteed to exist.
Regular units are looked up via `Cardinal_ConvertTypeToSquadBlueprint`
for the enemy's civ, **with a fallback to champion BPs** if the type
doesn't resolve. Worst case = all champions for the wave; best case =
civ-flavored regulars led by elite champions.

Rams are spawned via `Cardinal_ConvertTypeToSquadBlueprint` with several
candidate type strings (`"ram"`, `"scar_ram"`, etc.). If none resolves,
rams are silently skipped.

## Player count scaling

Wave size scales linearly with defender count, capped at 8×. Champions
scale at half rate (so they stay "elite leaders" rather than swarming).

| Players | Regulars × | Champions × |
|---|---|---|
| 1 | 1× (base) | 1× |
| 2 | 2× | 1× (ceil(2/2)) |
| 4 | 4× | 2× |
| 6 | 6× | 3× |
| 8 | 8× | 4× |

**Example** at 30+ min with 8 defenders:

- Per spearman spot: 96 spearman + 4 champion + 8 rams
- Per cavalry spot: 80 horseman + 4 champion + 8 rams
- **Total across 4 spots: ~400 units + 32 rams**

That's a lot, but proportional for 8 defenders' worth of military.

## Enemy buff stacking

Each bridge crossed permanently buffs the enemy:

- **+10% HP** (Modifier_Create on enemy's military EBPs - applies to
  current and all future enemy military)
- **+10% damage** (Modify_WeaponDamage on existing enemy military
  squads; new spawns won't have this portion because the engine doesn't
  expose a persistent damage modifier)

Cross all three bridges → enemy military has +30% HP and existing enemy
squads have +30% damage. The damage portion is weaker over time as new
units spawn without it; you can extend the system to hook
`GE_BuildItemComplete` for enemy units if you want full damage parity.

## Tuning knobs

At the top of [`bridgeEvents.scar`](../scripts/bridgeEvents.scar):

```lua
BRIDGE_DETECTION_RADIUS  = 30    -- tiles; how close a defender unit
                                 -- must be to the bridge marker to
                                 -- count as a crossing
BRIDGE_CHECK_INTERVAL    = 2     -- seconds between proximity scans
BRIDGE_BUFF_HP           = 1.10  -- HP multiplier per crossing
BRIDGE_BUFF_DAMAGE       = 1.10  -- damage multiplier per crossing
BRIDGE_PLAYER_SCALE_MAX  = 8     -- cap on the player-count multiplier
```

To change which spec each `so*` marker uses, edit `BRIDGE_SPAWN_SPEC`:

```lua
BRIDGE_SPAWN_SPEC = {
    so1 = "spearman",
    so2 = "spearman",
    so3 = "cavalry",
    so4 = "cavalry",
}
```

To rebalance wave composition, edit `compositionFor()` - the per-spec,
per-time-tier counts table.

## Implementation notes

- **One trigger per tick.** With a 30-tile detection radius, a defender
  unit can be within range of multiple bridges simultaneously. We fire
  one bridge per tick (returning early after a successful trigger) so
  they stagger 2s apart instead of all firing at once.
- **`Cmd_AttackMove`.** Spawned squads sit idle if you don't give orders
  - the AI's command system doesn't always pick up newly-spawned units.
  We issue an `AttackMove` toward the Wonder position immediately after
  spawning each wave.
- **Wonder position** is read from Crucible's global `Wonder` EGroup
  (populated by `spawnWonderUnits()`), with a fallback to the `posAbbey`
  marker.
- **Per-bridge SGroup** (`bridgeEvents_ambush_bridge1`, etc.) - each
  wave is in its own group so a later bridge's `AttackMove` doesn't
  re-route an earlier wave.

## Disabling the bridge system

Simplest: remove the bridge markers from your scenario. The scanner
runs but never finds anything to trigger.

Cleaner: remove the `Rule_AddOneShot(tryStartBridgeEvents, 14)` line
from your entry script. Then the scanner never registers in the first
place.
