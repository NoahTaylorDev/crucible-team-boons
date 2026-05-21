# Installation

Adding the team boon vote to your own Crucible-compatible map.

## Prerequisites

- Age of Empires IV
- AOE4 Content Editor (free, installed from Steam/MS Store)
- A map mod project of your own. If you don't have one, create one in
  the Content Editor first (File → New Mod → Scenario).
- Coop Crucible subscribed via mod.io (search "Crucible" in-game).

## Step-by-step

### 1. Locate your scenario folder

Map mod projects on disk are typically at:

```
%USERPROFILE%\Documents\My Games\Age of Empires IV\mods\extension\local\<YourMod>\
```

or wherever you saved the project. The scenario folder inside it looks like:

```
<YourMod>\
└── assets\
    └── scenarios\
        └── <category>\
            └── <MapName>\
                ├── <MapName>.scenario      <- your map's binary
                ├── <MapName>.info
                └── ... (overrides, prefabdata, etc.)
```

This is where the four scripts go.

### 2. Copy the four .scar files

From `scripts/` in this repo, drop these into the scenario folder above:

- `scenario_entry.scar`  — launcher script (you'll rename this)
- `teamBoons.scar`       — boon definitions, helpers, GE handlers, debug heartbeat
- `teamBoonVote.scar`    — XAML panel + network event + vote tally
- `bridgeEvents.scar`    — bridge-crossing ambush system

### 3. Rename the entry script

AOE4 auto-attaches a `.scar` file by **filename match** against the
`.scenario` file. So you must rename `scenario_entry.scar` to your
scenario's base name.

| If your scenario is... | Rename to... |
|---|---|
| `MyMap.scenario` | `MyMap.scar` |
| `The Long Road.scenario` | `The Long Road.scar` |
| `Cú Chulainn.scenario` | `Cú Chulainn.scar` |

The other three files (`teamBoons.scar`, `teamBoonVote.scar`,
`bridgeEvents.scar`) keep their names — they're imported by relative
path from the entry script.

After renaming, your scenario folder looks like:

```
<MapName>\
├── <MapName>.scenario
├── <MapName>.scar          <- renamed from scenario_entry.scar
├── teamBoons.scar
├── teamBoonVote.scar
├── bridgeEvents.scar
└── ... (your existing files)
```

### 3.5. (Optional) Place bridge markers

If you want the bridge-crossing ambush system, place three SCAR markers
in your scenario named exactly:

- `bridge1`
- `bridge2`
- `bridge3`

Position them roughly in the middle of each bridge. Any marker type
works (Circle Trigger is fine); the scripts only read the position by
name. **If you don't place these markers, the bridge system is dormant
and the rest of the mod still works.**

The bridge events also use Crucible's existing side-objective markers
(`so1` through `so4`) as spawn locations for the ambush wave. These
should already be on your map if you set it up per Crucible's spec.

### 4. Rebuild your mod

In the Content Editor:

1. Open your mod project (File → Open Project → `<YourMod>.aoe4mod`).
2. The new `.scar` files should appear in the project tree. If not, close
   and reopen the project.
3. Build/publish (File → Publish, or your editor's equivalent). This
   regenerates `<YourMod>\archives\<YourMod>.sga` with the new scripts
   bundled.

### 5. Test in-game

1. Launch AOE4.
2. Confirm both **Coop Crucible** and **your map mod** are enabled in the
   Mods menu.
3. Create a Custom Game / Skirmish:
   - **Map:** your map
   - **Game Mode / Win Condition:** **Coop Crucible** (this is mandatory —
     without it the team-vote scripts won't find the Crucible globals they
     depend on and will silently fail)
4. Start the match.
5. At about the **10-second mark** you should see:
   - A "TEAM BOON VOTE" event-cue announcement
   - A centered card panel with three boons
6. Click any card or wait 30s. The winning boon applies, and Crucible's
   normal per-player picks continue on its standard schedule.
7. **If you placed bridge markers:** walk a unit onto any bridge. You
   should see the red "Your advance does not go unnoticed!" popup + a
   raid wave spawning at your side-objective markers.
8. **If `DEBUG_MODE = true`** (default in this repo): every minute, a
   blue cue shows game time + per-defender squad counts. Useful for
   confirming the scripts stayed alive and for diagnosing late-game
   issues.

## Publishing to mod.io

When you're ready to share:

1. **File → Publish to mod.io** (or your editor's equivalent label).
2. Fill out the mod.io listing form.
3. **Important:** in your mod description, mention that **Coop Crucible must
   be selected as the game mode** for the team-vote layer to function.
   Otherwise players will pick "Standard" or "Empire Wars" and wonder why
   nothing happens (and the warnings.log will fill with nil-call errors).

For mod.io discoverability among Crucible players, include "Crucible" in
the description — that's how Coop Crucible map seekers find compatible
maps in the in-game browser.

## Verification

After launching once, you can spot-check that everything attached correctly
by looking at `warnings.log` at:

```
%USERPROFILE%\Documents\My Games\Age of Empires IV\warnings.log
```

Search for `Loading step: [Scenario Lua System]` and `LoadWinCondition`.
Both should appear without any `*FATAL SCAR ERROR` lines mentioning your
team-boon scripts. If you do see errors, see
[`docs/troubleshooting.md`](troubleshooting.md).

## What's NOT in this repo

- Your actual scenario file (`.scenario`) — that's specific to your map
- Map terrain, prefab data, overrides, etc. — same
- A working `.sga` build — you produce that by rebuilding in the Content
  Editor after adding the scripts

The repo is just the layer that sits on top of any Crucible-compatible map.
