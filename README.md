# Crucible Team Boons

A scenario-level extension for [Coop Crucible](https://mod.io) that layers
**three game-changing systems** on top of any Crucible map:

1. **Team-wide opener vote** - defenders pick a shared boon at game start
2. **Bridge ambush events** *(map-dependent)* - crossing a bridge for the
   first time triggers an enemy wave + a stacking enemy buff
3. **Debug heartbeat** - minute-by-minute pulse + pcall error reporting,
   so late-game crashes are easier to diagnose

> **For modders building Crucible-compatible maps.** Drop the four `.scar`
> files into your scenario folder, rename `scenario_entry.scar` to match
> your map name, and rebuild. No fork of Crucible required.

---

## What it adds to a Crucible match

### Team boon vote (10s in)

All defenders see a centered XAML card panel with **three randomly-sampled
boons from a pool of 21**. The panel is styled to look native - same
template Crucible itself uses for the per-player picker. Clicking a card
casts your vote and closes the panel locally; clicks are synced via
`Network_CallEvent`. At 30 seconds (or once every defender has voted) the
winning boon is applied team-wide and Crucible's normal scheduled picks
resume on schedule.

The 21 boons cover several design axes:

| Axis | Boons |
|---|---|
| **Trade-off combat stats** | Iron Skin, Berserker Frenzy, Quick March, Glass Houses |
| **Economy** | War Chest, Bountiful Strain, Frontier Workers, Bounty Hunter |
| **Defense** | Mighty Keeps, Sacred Site, Hold The Line |
| **Specialty unit focus** | Mighty Cavalry, Shield Wall, Foot Soldier's Oath, Archer's Pact, Cavalier's Path |
| **Tempo / pace** | Blitz Doctrine |
| **Team coordination** | United Front |
| **Risk / pressure** | Berserker Pact, Wartime Conscription |
| **Wild card** | Giant Nest of Bees (free siege weapon per defender) |

Each boon has both an upside and a trade-off - usually a stat penalty, a
soft cost-inflation lockout on off-spec units, or a structural weakness
like reduced building HP. See
[`scripts/teamBoons.scar`](scripts/teamBoons.scar) for the full list with
exact multipliers.

### Bridge ambush events (whenever a defender crosses a bridge)

If your map places markers named `bridge1`/`bridge2`/`bridge3`, the first
defender unit to cross each bridge triggers:

- A **raid wave** spawning at every side-objective marker (`so1`–`so4`),
  composed of spearmen + champion leaders from two flanks and cavalry +
  champion leaders from the others
- A **stacking enemy buff** (+10% HP and +10% damage on enemy military,
  per bridge crossed - so all three bridges = +30%/+30%)
- A **red popup**: *"Your advance does not go unnoticed!"* + description
  of the wave + buff stack

**Wave scaling:**
- Composition scales with game time (more units after 10 / 20 / 30 min,
  rams join the wave at 30+ min)
- Wave size scales linearly with defender count (capped at 8×) so 8v
  lobbies get proportional pressure

### Debug heartbeat (silent unless DEBUG_MODE = true)

A minute-by-minute event cue showing game time, per-defender squad counts,
and cumulative error counts from instrumented handlers. If the match
crashes, the **last heartbeat** tells you roughly when it died. Combined
with pcall wraps in the heavy hot-paths (Sacred Site heal aura, GE event
handlers), most squad-state issues become visible red `DBG ERROR ...`
cues instead of fatal SCAR errors.

---

## Requirements

- **Age of Empires IV** with the Content Editor installed (free)
- **Coop Crucible** subscribed via mod.io
  (the layer calls Crucible globals like `isMeleeInf`, `WonderUnits`,
  `Network_CallEvent`; without Crucible loaded as the game mode, the
  scripts throw nil-call errors and silently die)
- A Crucible-compatible map mod project of your own

---

## Quickstart

1. **Subscribe to Coop Crucible** in the in-game mod browser.
2. **Open your map mod project** in the Content Editor.
3. **Copy four files** into your scenario folder
   (`assets\scenarios\<folder>\<MapName>\` next to your `.scenario` file):
   - `scripts/scenario_entry.scar` - **rename to match your scenario filename**
     (e.g., `MyMap.scenario` → `MyMap.scar`)
   - `scripts/teamBoons.scar` - leave as-is
   - `scripts/teamBoonVote.scar` - leave as-is
   - `scripts/bridgeEvents.scar` - leave as-is
4. *(Optional, for bridge events)* place markers named `bridge1`,
   `bridge2`, `bridge3` on each bridge in your map. Without them the
   bridge system is dormant.
5. **Rebuild and publish** your map mod (locally or to mod.io).
6. **Test:** launch a custom game on your map with **Coop Crucible** as
   the game mode. ~10s in, the vote panel should appear.

Full step-by-step: [`docs/installation.md`](docs/installation.md).

---

## Documentation

- [Installation](docs/installation.md) - step-by-step for adding to your map
- [Architecture](docs/architecture.md) - how scenario scripts coexist with
  Crucible's win condition without forking; the per-squad-flag scanner
  pattern; XAML reuse strategy
- [Adding boons](docs/adding-boons.md) - schema + worked examples for each
  boon archetype (stat buff, resource grant, unit spawn, soft lockout,
  per-tick scanner, GE_EntityKilled hook)
- [Bridge events](docs/bridge-events.md) - wave composition, scaling
  formulas, and the marker conventions
- [Troubleshooting](docs/troubleshooting.md) - every gotcha we hit while
  building this, with fixes
- [Crucible integration guide](docs/crucible-integration.md) - for
  **SunRunner** (Coop Crucible's author): how to upstream this layer
  directly into Crucible instead of running as a scenario-side extension

---

## Credits

- **Coop Crucible** by SunRunner - the host mod this layer extends. The
  XAML card panel, modifier conventions, network event pattern, GE event
  handlers, and many helper functions (`isMeleeInf`, `isRangedInf`,
  `isCav`, `WonderUnits`, `Wonder`) are reused directly from Crucible.
  Huge thanks to the project for the solid foundation and well-organized
  SCAR code.

## License

MIT - see [LICENSE](LICENSE).
