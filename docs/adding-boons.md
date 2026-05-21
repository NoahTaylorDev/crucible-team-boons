# Adding boons

How to extend the team boon pool with your own ideas.

## Schema

Each boon is two parts:

1. **Table entry** in `teamBoons` (declarative metadata)
2. **Apply function** in `grantTeamBoon[i]` (what actually happens when the
   boon wins the vote)

The **index `i` in `grantTeamBoon[i]` must match the position in `teamBoons`.**

### Table entry

```lua
{
    name = "MyNewBoon",                                  -- stable id (no spaces)
    head = "My New Boon",                                -- display title
    desc = "Brief description with the trade-off",       -- shown on the card
    icon = "icons\\races\\common\\units\\spearman",      -- icon path (reuse Crucible's)
},
```

Icons live in `icons\races\` (vanilla) or `icons\races\crucible_mode\boons\`
(Crucible's custom boon icons). Picking one that matches the flavor is
purely cosmetic.

### Apply function

```lua
grantTeamBoon[N] = function(playerIDs)
    for _, pid in pairs(playerIDs) do
        -- pid is a player handle (userdata from World_GetPlayerAt).
        -- Apply your effects here.
    end
end
```

`playerIDs` is a list of defender player handles. For most effects you
loop and apply per-player.

## Helpers available

These live at the top of `teamBoons.scar` and are local to the file:

| Helper | Use for |
|---|---|
| `modifyUnitTypeForPlayer(pid, type, modifierString, multiplier)` | Persistent modifier on all units of a single type (`"military"`, `"villager"`, etc.) |
| `applyModifierToEBPs(pid, predicate, modifierString, multiplier)` | Same, but with an arbitrary predicate function for finer control |
| `inflateCostForEBPs(pid, predicate, factor)` | Multiply all 4 resource costs of matching EBPs (used for soft lockouts) |
| `isMeleeInfEBP / isRangedInfEBP / isCavEBP` | Predicates for the three unit families |
| `setUnitMods(pid, { meleeDamage=N, archerRange=N, cavDamage=N })` | Set per-player flags read by the GE_BuildItemComplete handler (use this when you need persistent damage or range buffs) |
| `ensureBuildHookRegistered()` | Call once when you start a boon that uses `setUnitMods` |

## Worked examples (one per archetype)

### 1. Simple stat buff with a trade-off

```lua
{
    name = "Warband",
    head = "Warband",
    desc = "All units +40% speed but lose 25% HP",
    icon = "icons\\races\\common\\abilities\\speed",
},
```

```lua
grantTeamBoon[N] = function(playerIDs)
    for _, pid in pairs(playerIDs) do
        modifyUnitTypeForPlayer(pid, "military", "speed_maximum_modifier",  1.40)
        modifyUnitTypeForPlayer(pid, "military", "health_maximum_modifier", 0.75)
    end
end
```

### 2. Free resources

```lua
{
    name = "TreasureChest",
    head = "Treasure Chest",
    desc = "+1500 gold and +1500 stone to the team",
    icon = "icons\\caster_ui\\medium\\gold_gather",
},
```

```lua
grantTeamBoon[N] = function(playerIDs)
    for _, pid in pairs(playerIDs) do
        Player_AddResource(pid, RT_Gold,  1500)
        Player_AddResource(pid, RT_Stone, 1500)
    end
end
```

### 3. Spawn a free unit per defender

```lua
{
    name = "RangerEscort",
    head = "Ranger Escort",
    desc = "Each defender receives a champion archer",
    icon = "icons\\races\\common\\units\\archer",
},
```

```lua
grantTeamBoon[N] = function(playerIDs)
    local bp = BP_GetSquadBlueprint("unit_archer_champion_rogue")
    if not bp then return end
    local sg = SGroup_CreateIfNotFound("teamBoon_RangerEscortSG")
    for _, pid in pairs(playerIDs) do
        local tcs = Player_GetAllEntitiesFromType(pid, "town_center_capital")
        if EGroup_Count(tcs) > 0 then
            local pos = Util_GetOffsetPosition(EGroup_GetPosition(tcs), 5, 5)
            UnitEntry_DeploySquads(pid, sg, { { sbp = bp, numSquads = 1 } }, pos)
        end
    end
end
```

Squad blueprint names - look in
[Crucible's `gameplay/functions.scar`](https://github.com/...) (`championBPs`
list) or `gameplay/units.scar` for inspiration. They follow patterns like
`unit_<type>_<age>_<civ_suffix>` for civ units and
`unit_<type>_champion_rogue` for neutral champion variants.

### 4. Damage or range buff (current + future units via GE hook)

`Modifier_Create` doesn't expose persistent damage or range modifiers in
this engine. To buff damage or range for all current AND future units of
a family, you set a per-player flag and let the GE handler apply
`Modify_WeaponDamage` / `Modify_WeaponRange` per-squad as units are built.

```lua
{
    name = "Sharpshooters",
    head = "Sharpshooters",
    desc = "Ranged infantry double their range; ranged costs +50%",
    icon = "icons\\races\\common\\units\\crossbowman",
},
```

```lua
grantTeamBoon[N] = function(playerIDs)
    ensureBuildHookRegistered()  -- one-time hook registration
    for _, pid in pairs(playerIDs) do
        -- HP/cost work via Modifier_Create on EBPs
        applyModifierToEBPs(pid, isRangedInfEBP, "resource_entity_cost_food", 1.50)
        applyModifierToEBPs(pid, isRangedInfEBP, "resource_entity_cost_gold", 1.50)

        -- Range buff is per-squad. Flag it; GE handler applies on each build.
        setUnitMods(pid, { archerRange = 2.00 })

        -- Apply to existing ranged squads too (so units already trained
        -- before the boon also get the buff).
        local sg = Player_GetSquadsFromType(pid, "military")
        SGroup_Filter(sg, rangedInf, FILTER_KEEP)
        if SGroup_Count(sg) > 0 then
            Modify_WeaponRange(sg, "hardpoint_01", 2.00)
        end
    end
end
```

Available `setUnitMods` flag keys (handled by the existing GE handler):
- `meleeDamage` - `Modify_WeaponDamage` for `isMeleeInf(squad)`
- `archerRange` - `Modify_WeaponRange` for `isRangedInf(squad)`
- `rangedDamage` - `Modify_WeaponDamage` for `isRangedInf(squad)`
- `cavDamage` - `Modify_WeaponDamage` for `isCav(squad)`
- `allMilDamage` - `Modify_WeaponDamage` for any military squad
- `villagerDamage` - `Modify_WeaponDamage` for villagers

To add a new flag (e.g., `monkHealRange`), extend the handler in
`teamBoons.scar` to check for the flag and run the appropriate `Modify_*`
call. ~3 lines.

### 5. Soft lockout (force-into specialty)

Crucible's per-civ squad blueprint lookup is fragile, so the cleanest way
to push players toward a build is the **cost multiplier** approach. The
unit stays buildable but the price makes it economically impossible.

```lua
{
    name = "InfantryDoctrine",
    head = "Infantry Doctrine",
    desc = "Melee infantry +50% HP; ranged and cavalry cost 10x more",
    icon = "icons\\races\\common\\units\\manatarms",
},
```

```lua
grantTeamBoon[N] = function(playerIDs)
    for _, pid in pairs(playerIDs) do
        applyModifierToEBPs(pid, isMeleeInfEBP, "health_maximum_modifier", 1.50)
        inflateCostForEBPs(pid, isRangedInfEBP, 10.0)
        inflateCostForEBPs(pid, isCavEBP, 10.0)
    end
end
```

### 6. Building / structure effects

For keeps (spawned at game start by Crucible), apply once using
`Modify_*` calls on the entity group:

```lua
{
    name = "FortressKeeps",
    head = "Fortress Keeps",
    desc = "Keeps gain +25% HP and +1 sight, but cannot be repaired",
    icon = "icons\\races\\common\\buildings\\keep",
},
```

```lua
grantTeamBoon[N] = function(playerIDs)
    for _, pid in pairs(playerIDs) do
        local keepEG = Player_GetAllEntitiesFromType(pid, "scar_keep")
        EGroup_FilterUnderConstruction(keepEG, FILTER_REMOVE)
        if EGroup_Count(keepEG) > 0 then
            Modify_EntityMaxHealth(keepEG, 1.25, MUT_Multiplication)
            Modify_SightRadius(keepEG, 1.20)
        end
    end
end
```

For outposts (built dynamically), you'd also need a
`GE_ConstructionComplete` hook to catch new ones - see Crucible's
`onConstructionComplete` (boonsystem.scar:510) for the pattern.

### 7. Recurring effects (heal aura, periodic spawn, etc.)

For something that happens repeatedly, register a `Rule_AddInterval`:

```lua
teamBoon_blessedDefenders = nil

function teamBoon_blessedHealSquad(groupid, itemindex, squad)
    Squad_SetHealth(squad, 1)  -- full heal
end

function teamBoon_blessedTick()
    if not teamBoon_blessedDefenders then return end
    for _, pid in pairs(teamBoon_blessedDefenders) do
        SGroup_ForEach(Player_GetSquads(pid), teamBoon_blessedHealSquad)
    end
end

grantTeamBoon[N] = function(playerIDs)
    teamBoon_blessedDefenders = playerIDs
    Rule_AddInterval(teamBoon_blessedTick, 30)  -- every 30s
end
```

Important: callback functions must be **named globals**, not anonymous
closures. AOE4 SCAR rejects unnamed functions as rule/event callbacks.

### 8. Per-tick scanner with permanent one-shot buff

For boons like Hold The Line, Berserker Pact, and United Front, where
units acquire a buff once they meet a condition and keep it forever. The
infrastructure is already in `teamBoons.scar`; you just need to add a
new active flag, a new flag table, and a new branch in the tick scanner.

```lua
{
    name = "DesperateValor",
    head = "Desperate Valor",
    desc = "Military gains permanent +50% damage after surviving a 30%-or-lower HP scare",
    icon = "icons\\races\\common\\abilities\\heal",
},
```

In `teamBoons.scar`, add a flag table and active flag near the others:

```lua
teamBoon_desperateBuffed = teamBoon_desperateBuffed or {}  -- [squadID] = true
teamBoon_desperateActive = false
```

Add a branch in `teamBoon_buffsTick`:

```lua
if teamBoon_desperateActive then
    local hp = Squad_GetHealthPercentage(squad, true) or 1
    if hp < 0.30 then
        applyOnceBuff(squad, teamBoon_desperateBuffed, 1.50, nil)
    end
end
```

And the grantTeamBoon:

```lua
grantTeamBoon[N] = function(playerIDs)
    teamBoon_desperateActive = true
    refreshDefenderCache()
    ensureBuffsTickRegistered()
end
```

That's it. The scanner takes care of iteration and de-duplication.

### 9. Event-driven boon (GE_EntityKilled / GE_ConstructionComplete)

For boons that react to in-game events - e.g., "gain resources when an
enemy keep dies" (Bounty Hunter), or "buff your wonder when an enemy
unit dies near it" - use the engine's global event hooks.

```lua
{
    name = "ScalpHunter",
    head = "Scalp Hunter",
    desc = "+50 gold every time you kill an enemy military unit",
    icon = "icons\\caster_mode\\team_header\\resource_gold",
},
```

```lua
teamBoon_scalpHunterPlayers = teamBoon_scalpHunterPlayers or {}

function teamBoon_onScalp(context)
    if not context or not context.victim or not context.killer then return end
    if not Entity_IsOfType(context.victim, "military") then return end
    if World_OwnsEntity(context.killer) then return end  -- skip neutral kills

    local killerOwner = Entity_GetPlayerOwner(context.killer)
    if not killerOwner or not Player_IsHuman(killerOwner) then return end
    if not teamBoon_scalpHunterPlayers[killerOwner] then return end

    pcall(Player_AddResource, killerOwner, RT_Gold, 50)
end

local _teamBoonScalpHookRegistered = false
local function ensureScalpHookRegistered()
    if _teamBoonScalpHookRegistered then return end
    if type(Rule_AddGlobalEvent) ~= "function" then return end
    local ok = pcall(Rule_AddGlobalEvent, teamBoon_onScalp, GE_EntityKilled)
    if ok then _teamBoonScalpHookRegistered = true end
end

grantTeamBoon[N] = function(playerIDs)
    ensureScalpHookRegistered()
    for _, pid in pairs(playerIDs) do
        teamBoon_scalpHunterPlayers[pid] = true
    end
end
```

Available global events Crucible registers (and you can register more):

| Event | Context fields | Use |
|---|---|---|
| `GE_BuildItemComplete` | `context.player`, `context.spawnedSquad`, `context.pbg` | New unit built |
| `GE_ConstructionComplete` | `context.player`, `context.entity`, `context.pbg` | New building finished |
| `GE_EntityKilled` | `context.victim`, `context.killer`, `context.victimOwner`, `context.victimSquad` | Anything dies |
| `GE_UpgradeComplete` | `context.executer`, `context.upgrade` | Tech researched |

Register multiple handlers per event safely - they all fire.

## Verified modifier string reference

Strings that work with `Modifier_Create(MAT_EntityType, "STRING", MUT_Multiplication, false, factor, ebp)`:

```
health_maximum_modifier
speed_maximum_modifier
resource_entity_harvest_rate_food
resource_entity_harvest_rate_wood
resource_entity_harvest_rate_gold
resource_entity_harvest_rate_stone
resource_carry_capacity_food
resource_carry_capacity_wood
resource_carry_capacity_gold
resource_carry_capacity_stone
resource_entity_cost_food
resource_entity_cost_wood
resource_entity_cost_gold
resource_entity_cost_stone
```

All taken from Crucible's `boons.scar` (the source of truth). If you find
or guess at additional strings, test them - wrong strings silently no-op,
they don't throw errors.

## Testing your boon

While iterating, force your boon to always show up + always win to skip
the random sampling. In `teamBoonVote.scar` find `pickCandidateIndices`
and `pickWinningSlot`, then:

```lua
local function pickCandidateIndices()
    return { N, N+1, N+2 }    -- replace with your new boon indices
end

local function pickWinningSlot()
    return 1                  -- always slot 1
end
```

Strip these temp hacks before publishing. (We did exactly this during
initial dev - see git history.)

## Adding diagnostic cues

Since `print()` doesn't surface in `warnings.log` for scenario scripts,
use `UI_CreateEventCueClickable` to display debug info on screen:

```lua
UI_CreateEventCueClickable(-1, 20, 0, 30,
    "DBG: my boon applied to " .. tostring(#playerIDs) .. " players",
    Loc_Empty(), "high_priority",
    "icons\\event_queue_high_priority_large", "",
    255, 255, 0, 255, ECV_Queue | ECV_Title, nothing)
```

The yellow cues are very visible at the top of the screen.
