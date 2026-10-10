# Node Reference

Every node the built-in schema (`Editor/AbilityGraph/base.afschema`) declares, by category.

Project schemas can add nodes and override built-in ones — see [Schema Reference](Schema-Reference).

**Conventions used below**

- *Variable* fields accept the [ability-variable syntax](Values-And-Variables#the-syntax) and also expose
  a Value input port.
- *Port* fields are connections to child nodes, not inline controls.
- **Applyer Source Filter** appears on every effect-targeting node and decides which instances count as
  the same source: `Any` / `SameCurrent` (this exact source) / `SameRoot` (any proxy of the same caster).
  Default `SameRoot`.
- **Source** appears on every value that reads from a subject: `Target` (the current target), `Caster`
  (the current source entity — the effect carrier during effect and aura casts), `Root` (the original
  caster).
- Actions work on the cast's current target, resolved through the cast's current
  [filter](Relations-And-Target-Filters#the-filter-stack). They carry no condition of their own —
  wrap gated work in `Action.DoWithCondition`.
- Every node here also carries its description as a hover tooltip in the graph editor; this page is the
  long form of the same text.

**Jump to:** [Ability](#ability) · [Effect](#effect) · [Effect Actions](#effect-actions) ·
[Executors](#executors) · [Timers](#timers) · [Actions](#actions) · [Action Areas](#action-areas) ·
[Values](#values) · [Conditions](#conditions) · [Target Collectors](#target-collectors) ·
[Target Sorters](#target-sorters) · [Attribute Modifiers](#attribute-modifiers) ·
[Costs](#costs) · [Cooldowns](#cooldowns) · [Entity Spawners](#entity-spawners) ·
[Entity Configs](#entity-configs) · [Animation Actions](#animation-actions) · [Info](#info-block)

---

## Ability

### `Ability.Base`

Root node of an ability: identity, display data, use gates and the root of the cast sequence. One per
ability in the library, created from the library list rather than the Create menu.

| Field | Kind | Default | Meaning |
|---|---|---|---|
| **ID** | uint | `0` | Unique ability id. Casters, actions and descriptions all address the ability by it. |
| **Internal Name** | string | `""` | Authoring name. Shown in the library list. |
| **Info** | port (Info) | — | Display data: name, description, icon. See [Info](#info-block). |
| **Range Min** | float | `0` | Minimum distance to the target. `0` = no minimum. |
| **Range Max** | float | `0` | Maximum distance to the target. **`0` = unlimited.** |
| **Cooldown** | port (Cooldown) | — | Cooldown started after the ability is used. Empty = no cooldown. |
| **Affect GCD** | bool | `true` | Whether this ability triggers the global cooldown and is blocked by it. |
| **Targeting Type** | enum `AbilityTargetType` | `Subject` | Targeting subtype the caller must supply. A mismatch aborts the cast with `MismatchTargetingType`. |
| **Target Categories** | tagList `EntityCategory` | `[]` | Base category filter for valid targets. Empty = no filter. |
| **Category Match** | enum `TagMatch` | `Any` | How categories are matched: `Any` / `All` / `None`. |
| **Target Relations** | tagList `EntityRelation` | `[]` | Base caster-relative relation filter. Empty = no filter. |
| **Relation Match** | enum `TagMatch` | `Any` | How relations are matched: `Any` / `All` / `None`. |
| **Cost** | port (Cost) | — | What the cast requires. Checked before the cast starts; spent when the cast commits (**Burn Cost On Activation**) or by `Action.AbilityBurnCost`. |
| **Burn Cost On Activation** | bool | `true` | Pays the **Cost** when the cast commits, right after **On Activated**. Turn off to pay it yourself with `Action.AbilityBurnCost` — at the end of a channel, per tick, or never (cost as a pure gate). |
| **Activation Condition** | port (Condition) | — | Checked once before the cast starts. Failing blocks the ability with `ConditionsNotMet`. The only condition checked before GCD, cost and cooldown are spent. |
| **On Activated** | actionList | `[]` | Runs right after the checks pass, before the executor chain starts. |
| **Executor** | port (Executor) | — | First stage of the cast sequence. **Empty = instant ability** (activated, then finished). |
| **On Finished** | actionList | `[]` | Runs when the executor chain ends, or immediately for an instant ability. The success flag reaches actions through the cast. |

The four filter fields together form the ability's base `CTargetFilter`: the cast's original filter.

---

## Effect

### `Effect.Base`

Root node of an effect: a lasting state on a subject. Owns its timer, its stacking and its lifecycle
action lists, and composes behaviour from a list of effect actions. One per effect in the library.

| Field | Kind | Default | Meaning |
|---|---|---|---|
| **ID** | uint | `0` | Unique effect id. Actions and conditions reference the effect by it. |
| **Internal Name** | string | `""` | Authoring name. Shown in the library list. |
| **Info** | port (Info) | — | Display data: name, description, icon. |
| **Variant** | enum `EffectVariant` | `Neutral` | Buff-bar classification: `Neutral` / `Positive` / `Negative` / `Special`. |
| **Class** | enum `EffectClass` | `Unknown` | Classification used by *Remove Effects By Class* (magic, poison, curse, ...). |
| **Single Source** | bool | `false` | Only one source at a time can keep this effect on a subject. |
| **Timer** | port (Timer) | — | Duration and tick schedule. Every tick is forwarded to all effect actions. |
| **Additional Duration Max (ms)** | int | `-1` | Total time *Add Effect Duration* may add over the effect's lifetime. Negative = no limit, `0` = the duration cannot be changed, positive = budget in ms. |
| **Stacking Type** | enum `EffectStacking` | `None` | `None` / `Common` (one shared count and timer) / `Individual` (own end time per stack). |
| **Max Stacks** | int | `1` | Stack cap. Negative = uncapped. |
| **Initial Stacks** | int | `1` | Stacks granted on the first application. |
| **Expire On Zero Stacks** | bool | `false` | Expire as soon as the stack count reaches zero. |
| **On Apply** | actionList | `[]` | Runs when the effect lands on a subject. |
| **On Expire** | actionList | `[]` | Runs when the effect's timer runs out. Not run when it ends by running out of stacks — only **On Remove** fires then. |
| **On Remove** | actionList | `[]` | Runs when the effect leaves the subject, for any reason. |
| **Effect Actions** | effectActionList | `[]` | Ongoing behaviour while the effect is active — see below. |

> **Additional Duration Max** only bounds the *running total* of `Action.EffectAddDuration`, not the
> effect's own duration. Set it to `0` to make the effect's timer untouchable; an action that sets
> **Over Maximum** bypasses the field either way.

---

## Effect Actions

Ongoing behaviour hooked into an effect's lifecycle. An effect can carry several.

### `EffectAction.Periodic`

Runs actions on the effect carrier on every effect tick. Tick rate comes from the effect's timer.

| Field | Kind | Meaning |
|---|---|---|
| **On Tick** | actionList | Run each tick. |

### `EffectAction.Constant`

Keeps attribute modifiers applied while the effect is active.

| Field | Kind | Meaning |
|---|---|---|
| **Modifiers** | modifierList | Applied on apply, re-baked on stack or value change, removed on remove. Stack scaling belongs in each modifier's value expression (`&{StacksCount}`), not a separate flag. |

### `EffectAction.Aura`

Watches an area around the effect carrier and runs actions on subjects entering, leaving and staying
inside.

| Field | Kind | Default | Meaning |
|---|---|---|---|
| **Area** | port (ActionArea) | — | Shape sampled around the carrier. |
| **Target Categories** | tagList `EntityCategory` | `[]` | Category filter for the entities found. Empty = no filter. |
| **Category Match** | enum `TagMatch` | `Any` | `Any` / `All` / `None`. |
| **Target Relations** | tagList `EntityRelation` | `[]` | Caster-relative relation filter for the entities found. Empty = no filter. |
| **Relation Match** | enum `TagMatch` | `Any` | `Any` / `All` / `None`. |
| **Query Period (ms)** | int | `-1` | How often the area is re-checked. Negative = the core config's `AuraDefaultQueryPeriod`. `0` = checked once, when the aura starts. |
| **On Enter** | actionList | `[]` | Runs per subject entering the area, including everyone already inside when the aura starts. Re-fires on re-entry. |
| **On Exit** | actionList | `[]` | Runs per subject leaving the area, including everyone still inside when the effect ends. |
| **On Tick** | actionList | `[]` | Runs per tracked subject on every effect tick. |

Aura actions run through the effect's own source (root = the original caster), so
`Action.EffectRemoveByID` with `SameRoot` cleans up exactly what the aura applied.

---

## Executors

One stage of a cast. Chained through **Post Executor**. See [Executors](Executors).

All executors share:

| Field | Kind | Default | Meaning |
|---|---|---|---|
| **Condition** | port (Condition) | — | Checked before this stage runs. Empty = always runs. Even on the first stage this runs **after** GCD, cost and cooldown are spent and On Activated has fired; gate the cast itself with the ability's **Activation Condition**. |
| **On Failed Condition** | enum | `BREAK` | `BREAK` — the cast ends and On Finished reports failure. `SKIP` — jump to the post executor instead. |
| **Can Continue** | bool | `false` | Allow `Continue()` to finish this stage early with success. Hidden on `Executor.Manual`, where it is always on. |
| **Break On Invalid Target** | bool | `true` | Break this stage once the cast's current targeting turns invalid (e.g. the target subject is destroyed; a multitarget only when none of its targets is left). Checked on start and every update. Hidden on `Executor.Instant` and `Executor.Manual`. |
| **Post Executor** | port (Executor) | — | Next stage, started after this one succeeds. |

### `Executor.Instant`

Runs its actions and completes in the same frame, then hands over to the next stage.

| Field | Kind | Meaning |
|---|---|---|
| **Actions** | actionList | Run when the stage starts. |

### `Executor.Timer`

Waits a fixed casting time, then finishes and hands over to the next stage.

| Field | Kind | Default | Meaning |
|---|---|---|---|
| **Casting Time (ms)** | variable | `0` | How long the stage waits. Baked on the first read, so mid-cast changes cannot shorten it. |
| **On Start** | actionList | `[]` | Runs when the stage begins. |
| **On Finished** | actionList | `[]` | Runs only when the wait completes successfully. |

### `Executor.Discharge`

Channel stage: runs start actions, fires tick actions while its timer runs, then finishes.

| Field | Kind | Meaning |
|---|---|---|
| **Discharge Timer** | port (Timer) | Drives the channel length and its ticks. |
| **On Discharge Start** | actionList | Runs when the channel begins. |
| **On Discharge Tick** | actionList | Runs on every tick of the channel. |
| **On Discharge Finished** | actionList | Runs when the channel ends normally. Skipped on a break. |

### `Executor.Manual`

Waits for an external `Continue()` / `Break()`. **Can Continue** is forced on.

| Field | Kind | Default | Meaning |
|---|---|---|---|
| **Wait Time (ms)** | variable | `0` | Auto-finish timer. `<= 0` waits indefinitely. |
| **Wait Behaviour** | enum | `Continue` | What the wait time does when it elapses. `Continue` — success plus On Continue. `Break` — failure plus On Break. |
| **On Start** | actionList | `[]` | Runs when the stage begins. |
| **On Continue** | actionList | `[]` | Runs when the stage finishes successfully. |
| **On Break** | actionList | `[]` | Runs when the stage finishes with a break. |

---

## Timers

Used by effects and by `Executor.Discharge`. **Tick Type** picks which of the three numbers is computed
at runtime from the other two.

Shared fields:

| Field | Kind | Default | Meaning |
|---|---|---|---|
| **Tick Type** | enum `EffectTickType` | `None` | `None`, `DynamicDuration`, `DynamicCount`, `DynamicPeriod`. |
| **Duration (ms)** | int | `-1` | Total length. `<= 0` = infinite. Entered for `None` / `DynamicCount` / `DynamicPeriod`, computed for `DynamicDuration`. |
| **Tick Period (ms)** | int | `0` | Time between ticks. Entered for `DynamicDuration` / `DynamicCount`, computed for `DynamicPeriod`. |
| **Tick Count** | int | `0` | Number of ticks. Entered for `DynamicDuration` / `DynamicPeriod`, computed for `DynamicCount`. |

### `Timer.Base`

Plain timer with fixed duration, tick period and tick count.

### `Timer.TimerEV`

Same, but the three numbers come from ability variables, evaluated when the timer starts. Hides the
fixed fields it replaces.

| Field | Kind | Meaning |
|---|---|---|
| **Duration (calc, ms)** | variable | Replaces the fixed duration, evaluated when the timer starts. |
| **Tick Period (calc, ms)** | variable | Replaces the fixed tick period. |
| **Tick Count (calc)** | variable | Replaces the fixed tick count. |

---

## Actions

### Apply

#### `Action.ApplyDamage`

Deals damage to the current target. The subject decides what the damage actually does.

| Field | Kind | Default | Meaning |
|---|---|---|---|
| **Damage Type** | enum `DamageType` | `Unknown` | Damage classification passed to the target. |
| **Damage** | variable | `0` | Damage amount. |
| **Modify Value By Stacks** | bool | `true` | Multiply the damage by the cast's `&{StacksCount}` (`1` outside a stacking effect). Turn it off when the expression already uses `&{StacksCount}`, or the stacks apply twice. |
| **Area** | port (ActionArea) | — | Optional. When connected, the damage also hits everyone inside the area around each target. |

#### `Action.ApplyHealing`

Heals the current target. The subject decides what the healing actually does.

| Field | Kind | Default | Meaning |
|---|---|---|---|
| **Heal** | variable | `0` | Heal amount. |
| **Modify Value By Stacks** | bool | `true` | Multiply the heal by `&{StacksCount}`, as above. |
| **Area** | port (ActionArea) | — | Optional splash, as above. |

#### `Action.ToSubjectsInArea`

Runs its child actions once for every subject found in the area.

| Field | Kind | Default | Meaning |
|---|---|---|---|
| **Area** | port (ActionArea) | — | Area searched for subjects. |
| **Actions** | actionList | `[]` | Run once per subject found. |
| **Include Initial Target** | bool | `true` | On: the current target is treated like any other subject — hit when it is inside the area. Off: it is skipped, so only the *other* subjects found are hit. |

#### `Action.ToSource`

Runs its child actions on the caster instead of the target. Use it for self-buffs and lifesteal.

| Field | Kind | Default | Meaning |
|---|---|---|---|
| **Actions** | actionList | `[]` | Run with the caster as the target. Skipped when the source has no subject, e.g. the environment. |
| **To Root Source** | bool | `false` | Off — the **current** source. On — the **root** source behind proxied sources such as effects and auras, i.e. the original caster. |

### Resource

#### `Action.ResourceRestore`

Restores a resource on the target — mana, energy, rage. The subject decides what happens to the pool:
the action only sends a restore event with the resource id and the amount.

| Field | Kind | Default | Meaning |
|---|---|---|---|
| **Resource** | enum `ResourceType` | `""` | Which resource pool. |
| **Value** | variable | `0` | Amount restored. |
| **Modify Value By Stacks** | bool | `true` | Multiply the amount by `&{StacksCount}`, as in `Action.ApplyDamage`. |
| **Area** | port (ActionArea) | — | Optional. When connected, the restore also hits everyone inside the area around each target. |

#### `Action.ResourceBurn`

Drains a resource from the target — mana burn, stamina cost, shield strip. The subject decides what
happens to the pool: the action only sends a burn event with the resource id and the amount.

| Field | Kind | Default | Meaning |
|---|---|---|---|
| **Resource** | enum `ResourceType` | `""` | Which resource pool. |
| **Value** | variable | `0` | Amount drained. |
| **Modify Value By Stacks** | bool | `true` | Multiply the amount by `&{StacksCount}`, as in `Action.ApplyDamage`. |
| **Area** | port (ActionArea) | — | Optional. When connected, the drain also hits everyone inside the area around each target. |

Both actions run with no target as long as an **Area** is connected; with neither, they are a no-op.
An ability's own declared cost is paid by its **Burn Cost On Activation** flag or by
`Action.AbilityBurnCost` — `Burn Resource` is a free-standing drain that ignores the cost list.

### Ability

#### `Action.AbilityBurnCost`

Pays the cost of the ability being cast, through the cast's source. No fields, no targeting.
Use it on abilities with **Burn Cost On Activation** off — place it at the point in the cast where the
cost should actually be spent. With the flag on the cost is already paid on commit, and this action
pays it again.

#### `Action.AbilityAddCharges`

Gives charges back to an ability — a refund on a killing blow, a proc that resets a dash. Capped at the
cooldown's **Max Charges**.

Act through the cast's source, not the target, and only affect abilities whose cooldown is
`Cooldown.Charges` — a no-op otherwise, and with no source at all.

| Field | Kind | Default | Meaning |
|---|---|---|---|
| **Target Ability** | enum | `This` | `This` — the ability being cast. `Other` — the ability id below. |
| **Ability ID** | uint | `0` | Ability that receives the charges. Used when **Target Ability** is `Other`. |
| **Count** | variable | `1` | Number of charges to add, rounded to an int. |

#### `Action.AbilityRemoveCharges`

Takes charges away from an ability — a disarm that eats a stored dash, a cost paid in charges rather
than a resource. Stops at zero.

Act through the cast's source, not the target, and only affect abilities whose cooldown is
`Cooldown.Charges` — a no-op otherwise, and with no source at all.

| Field | Kind | Default | Meaning |
|---|---|---|---|
| **Target Ability** | enum | `This` | `This` — the ability being cast. `Other` — the ability id below. |
| **Ability ID** | uint | `0` | Ability that loses the charges. Used when **Target Ability** is `Other`. |
| **Count** | variable | `1` | Number of charges to remove, rounded to an int. |

### Effect

#### `Action.EffectApply`

Applies an effect to the current target.

| Field | Kind | Default | Meaning |
|---|---|---|---|
| **Effect** | effectRef | `0` | Effect to apply. Drawn as a linked ghost node in the editor. |
| **If Already Exists** | enum `OnEffectExists` | `Refresh` | What to do when the target already carries this effect. `DoNothing` — skip. `Replace` — remove the old one (firing its On Remove) and apply a new one. `Refresh` — refresh it with the flags below. For single-source effects held by a **different** source, both `Replace` and `Refresh` force-replace with the current source. |
| **Refresh Flags** | flags `EffectRefresh` | `["Timer","CastProps"]` | What a refresh does. `Timer` — restart the duration from its configured value (time added by `Action.EffectAddDuration` is dropped); the tick schedule is kept, so frequent refreshes still tick. `CastProps` — update the stored cast data. `AddStack` — add a stack if the effect stacks. `ResetTickPhase` — restart the tick schedule from now. |
| **Applyer Source Filter** | enum | `SameRoot` | Which instances count as the same source. |

#### `Action.EffectRefresh`

Refreshes an effect already on the target. Does nothing when the effect is not there.

| Field | Kind | Default | Meaning |
|---|---|---|---|
| **Effect** | effectRef | `0` | |
| **Refresh Flags** | flags `EffectRefresh` | `["Timer","CastProps"]` | As above. |
| **Additional Stacks** | int | `0` | Stacks added when `AddStack` is set, capped at max; non-stacking effects unchanged. **`0` adds none** — set it to at least `1`. A negative value removes **all** stacks. |
| **Applyer Source Filter** | enum | `SameRoot` | |

#### `Action.EffectAddStack`

Adds stacks to an effect already on the target. Does nothing when the effect is not there.

| Field | Kind | Default | Meaning |
|---|---|---|---|
| **Effect** | effectRef | `0` | |
| **Stacks** | variable | `1` | Stacks to add per target, capped at the effect's maximum. `<= 0` = no-op. **The duration is not refreshed.** Non-stacking effects unchanged. `Individual` stacking pushes the current end time per added stack. |
| **Applyer Source Filter** | enum | `SameRoot` | |

#### `Action.EffectRemoveStack`

Removes stacks from an effect on the target. The effect ends when no stacks are left.

| Field | Kind | Default | Meaning |
|---|---|---|---|
| **Effect** | effectRef | `0` | |
| **Stacks (<0 = all)** | variable | `1` | Stacks to remove per target. Negative = all of them. Non-stacking effects count as one stack and are removed outright. `Individual` pops the oldest stacks first. |
| **Applyer Source Filter** | enum | `SameRoot` | |

#### `Action.EffectAddDuration`

Prolongs or shortens an effect on the target. Does nothing when the effect is not there.

| Field | Kind | Default | Meaning |
|---|---|---|---|
| **Effect** | effectRef | `0` | |
| **Duration (ms, +/-)** | int | `0` | Time added to the effect. Negative shortens it. |
| **Applyer Source Filter** | enum | `SameRoot` | |
| **Over Maximum** | bool | `false` | Ignore the effect's duration budget and apply the full time anyway. |

> Also a no-op when the effect does not allow extra duration. The allowance is the effect's
> **Additional Duration Max** (`< 0` = no limit — the default, `0` = cannot be changed, `> 0` = budget in
> ms), and it caps the running total of every such action. See [Effect](#effect).
>
> **Over Maximum** skips that allowance entirely: the full duration is applied even on an effect whose
> **Additional Duration Max** is `0`, and the running total is free to pass a positive budget. Use it for
> the one ability that is meant to outrank the cap the other sources share.

#### `Action.EffectRemoveByID`

Removes one specific effect from the target.

| Field | Kind | Default | Meaning |
|---|---|---|---|
| **Effect** | effectRef | `0` | |
| **Count (<0 = all)** | variable | `-1` | How many instances to remove per target. Negative = all matching. |
| **Applyer Source Filter** | enum | `SameRoot` | |

#### `Action.EffectRemoveByClass`

Removes effects of a class and variant from the target, **picked at random**. The dispel / purge action.

| Field | Kind | Default | Meaning |
|---|---|---|---|
| **Effect Class** | enum `EffectClass` | `Unknown` | Class of effects to remove. |
| **Effect Variant** | enum `EffectVariant` | `Neutral` | Variant of effects to remove — matched together with the class. |
| **Count (<0 = all)** | variable | `-1` | How many effects to remove per target. Negative = all matching. |
| **Applyer Source Filter** | enum | `SameRoot` | |

### Targeting

#### `Action.TargetsFilter`

Runs its child actions under a different target filter. The filter **fully replaces** the current one —
it does not intersect with the one below.

| Field | Kind | Default | Meaning |
|---|---|---|---|
| **Target Categories** | tagList `EntityCategory` | `[]` | Category filter used by the child actions. |
| **Category Match** | enum `TagMatch` | `Any` | `Any` / `All` / `None`. |
| **Target Relations** | tagList `EntityRelation` | `[]` | Caster-relative relation filter used by the child actions. |
| **Relation Match** | enum `TagMatch` | `Any` | `Any` / `All` / `None`. |
| **Lifetime** | enum | `Children` | `Children` — the filter applies to the child actions only. `Cast` — it also stays the cast's filter for everything that runs later (following actions, ticks, next executor stages), until another Cast-lifetime node replaces it or `Action.TargetingClean` drops it. |
| **Actions** | actionList | `[]` | Run under the filter. |

#### `Action.TargetsCollect`

Builds a new set of targets with a collector and runs its child actions on it.

| Field | Kind | Default | Meaning |
|---|---|---|---|
| **Collector** | port (TargetCollector) | — | Picks the new targets: an area, random points or a chain. |
| **Actions** | actionList | `[]` | Run with the collected targets. Skipped only when the collector produces no targeting at all (no collector, no area, no current targeting); an empty result still runs them, on an empty list. |
| **Behavior** | enum | `New` | `New` — use the collected targets on their own. `Append` — the current targets followed by the collected ones, when both are of the same concrete kind; a different kind falls back to `New`. The current targeting itself is never changed: the result is a new list. |
| **Lifetime** | enum | `Children` | `Children` — the targets exist for the child actions only. `Cast` — they also become the cast's targeting for everything that runs later (following actions, ticks, next executor stages, OnFinished), together with the filter in effect at collection time. |
| **Allow duplication** | bool | `false` | `Append` only: allow targets already in the current list to be added again. |

**Lifetime = Cast** is how one stage picks targets for the next: collect in a Timer's **On Finished**, then
spend them one per tick with `Action.MultitargetApplyAndCycle` in the following Discharge. A later
Cast-lifetime collect replaces them; `Action.TargetingClean` drops them.

#### `Action.TargetsSort`

Reorders the current multi-target list in place. Does nothing with a single target or with no sorter.
The reference point is the source's ability creation position.

| Field | Kind | Meaning |
|---|---|---|
| **Sorter** | port (TargetSorter) | Ordering rule: distance, health, random. A sorter that does not fit the target kind leaves the order alone. |

#### `Action.MultitargetApplyForEach`

Runs its child actions once per target in the current list, each time with that target alone as the
current targeting. The list is read, not cycled: its current target does not move, and children that sort,
cycle or append to it do not change the iteration. A single target runs exactly one iteration.

Before each iteration it sets two cast variables, and removes both after the last one:

| Variable | Value |
|---|---|
| `&{MultitargetCount}` | Number of targets iterated (the list's size when the node started). |
| `&{MultitargetIndex}` | 0-based index of the current target, `0` … `MultitargetCount - 1`. |

Nothing is set when the current targeting is a single target. The names are shared: a nested
`Action.MultitargetApplyForEach` or `Action.MultitargetApplyAndCycle` overwrites them, and after it
finishes they are gone until the next iteration sets them again. Copy them with `Action.CastVarSet`
first if a nested list needs the outer values.

```
MultitargetApplyForEach { ApplyDamage ${ @{damage} / &{MultitargetCount} } }   // split damage
MultitargetApplyForEach { ApplyDamage ${ @{damage} * (1 - 0.2 * &{MultitargetIndex}) } } // falloff
```

| Field | Kind | Meaning |
|---|---|---|
| **Actions** | actionList | Run once per target. |

#### `Action.MultitargetApplyAndCycle`

Runs its child actions **once** with the current target alone as the targeting, then advances the list to
the next one for the actions that follow. Use it to hand successive targets to successive branches, or —
on a Cast-lifetime list — one target to each tick.

While the child actions run, the cast variable `&{MultitargetCount}` holds the number of targets in the
list; it is removed when they finish. Nothing is set when the current targeting is a single target or an
empty list. A nested multitarget node overwrites it, as in `Action.MultitargetApplyForEach`.

| Field | Kind | Meaning |
|---|---|---|
| **Actions** | actionList | Run once, on the current target. |

#### `Action.TargetingClean`

Drops the targets and filter set with **Lifetime = Cast**, so the following actions run on the original
targeting again — the ability's initial target, or the effect carrier for an effect cast. Targets set by
enclosing nodes (`Action.ToSource`, `Action.ToSubjectsInArea`, an aura's per-subject scope) keep applying
until those nodes finish. No fields. No-op when nothing has Cast lifetime.

### Cast variables

Cast variables live for the duration of one cast and are referenced elsewhere as `&{name}`.

#### `Action.CastVarSet`

Stores a value in a cast variable, overwriting any previous one.

| Field | Kind | Default | Meaning |
|---|---|---|---|
| **Variable** | string | `""` | Free-form name. |
| **Value** | variable | `0` | Value to store. |

#### `Action.CastVarModify`

Adds to or subtracts from a numeric cast variable.

| Field | Kind | Default | Meaning |
|---|---|---|---|
| **Variable** | string | `""` | |
| **Value** | variable | `0` | Amount applied to the variable. |
| **Behavior** | enum | `Increase` | `Increase` adds the value, `Decrease` subtracts it. |
| **Add If Not Exists** | bool | `true` | Create the variable from the change when it is missing. |

#### `Action.CastVarDelete`

Removes a cast variable. Does nothing when it is not set.

| Field | Kind | Default | Meaning |
|---|---|---|---|
| **Variable** | string | `""` | |

### Subject

#### `Action.SubjectFlagAdd`

Adds a flag to the target. Flags are free markers your game reads — stunned, silenced, marked. Adding a
flag the target already carries changes nothing.

| Field | Kind | Default | Meaning |
|---|---|---|---|
| **Type** | enum | `Preset` | `Preset` — pick from the `SubjectFlag` enum. `Custom` — free-form string id. |
| **Flag** | enum `SubjectFlag` / string | `""` | The flag id to add. |

#### `Action.SubjectFlagRemove`

Removes a flag from the target. Removing a flag the target does not carry changes nothing.

| Field | Kind | Default | Meaning |
|---|---|---|---|
| **Type** | enum | `Preset` | `Preset` — pick from the `SubjectFlag` enum. `Custom` — free-form string id. |
| **Flag** | enum `SubjectFlag` / string | `""` | The flag id to remove. |

Both are a no-op when there is no target or the flag id is empty. Read flags back with
`Condition.TargetHasFlag`. Flags set this way are not tied to any effect — pair the two actions in an
effect's **On Apply** / **On Remove** when the marker should follow the effect's lifetime.

#### `Action.SubjectCustomEvent`

Sends a custom event to the target's `HandleAbilityEvent`. The escape hatch for anything the built-in
actions do not cover — knockback, camera shake, quest triggers.

| Field | Kind | Default | Meaning |
|---|---|---|---|
| **Event Name** | string | `""` | Event key your subject handles. Empty = no-op. |
| **Params** | paramMap | `[]` | Extra data sent with the event, as name / type / value entries, delivered as a `Dictionary<string, AFValue>`. |

### Flow

#### `Action.DoWithCondition`

Branches on a condition. **The only action that carries one** — wrap anything you want gated in its
**On True** list.

| Field | Kind | Default | Meaning |
|---|---|---|---|
| **Condition** | port (Condition) | — | Checked when the action runs. Empty counts as `true`. |
| **On True** | actionList | `[]` | Run when the condition passes. |
| **On False** | actionList | `[]` | Run when the condition fails. |

#### `Action.DoWithChance`

Rolls against a chance and branches. A chance above 1 buys an extra roll per whole `1.0`, but
**extra-roll failures do not trigger On Failed** — only the first roll can.

| Field | Kind | Default | Meaning |
|---|---|---|---|
| **Chance** | variable | `0` | Success chance, `0..1`. Values above 1 add extra rolls, clamped to [`max_action_iterations`](Core-And-Config#api). A non-finite chance runs neither list and warns. |
| **On Success** | actionList | `[]` | Run on a successful roll. |
| **On Failed** | actionList | `[]` | Run when the first roll fails. |

#### `Action.DoXTimes`

Repeats its child actions a number of times.

| Field | Kind | Default | Meaning |
|---|---|---|---|
| **Counter** | variable | `1` | How many times to run. `<= 0` runs nothing. Clamped to [`max_action_iterations`](Core-And-Config#api). |
| **Actions** | actionList | `[]` | Run in sequence, once per iteration. |

### Entity

#### `Action.SpawnEntity`

Spawns an entity prefab — projectile, trap, totem — and hands it the cast data and targeting.

| Field | Kind | Meaning |
|---|---|---|
| **Entity Spawner** | port (EntitySpawner) | Where and how the entity appears. |
| **Entity Config** | port (EntityConfig) | Entity data and prefab. Concrete configs come from your project schema. |

---

## Action Areas

Spatial queries used by damage/heal splash, `Action.ToSubjectsInArea`, collectors and auras. They use the
core config's **Physics Mask** and **Area Query Triggers** (trigger colliders are ignored by default). There
is no global cap on how many subjects an area returns — cap it where it matters: **Max Targets** on
`ActionArea.Ray` and `TargetCollector.AreaSubject`.

Offsets, where present, are applied in the resolved local frame after the forward vector is known:
X = right, Y = world up, Z = forward.

### `ActionArea.Circle`

Sphere around the targeting's position — the target subject, point or direction tip — or around the
source's creation point when there is no targeting.

| Field | Kind | Meaning |
|---|---|---|
| **Radius** | variable | Sphere radius. |

### `ActionArea.Cone`

Cone opening along the aim direction, measured on the XZ plane.

| Field | Kind | Meaning |
|---|---|---|
| **Angle (deg)** | variable | Total cone angle; the half-angle is checked against the forward vector. |
| **Radius** | variable | Cone length. |
| **Offset X / Y / Z** | float | Local-frame offset. |

### `ActionArea.Line`

Box stretched forward from the origin, for beams and cleaves.

| Field | Kind | Meaning |
|---|---|---|
| **Length** | variable | Box length along the forward direction. |
| **Width** | variable | Box width and height. |
| **Offset X / Y / Z** | float | Local-frame offset. |

### `ActionArea.Ray`

Ray cast forward from the origin, catching everything along its path.

| Field | Kind | Meaning |
|---|---|---|
| **Length** | variable | Ray length. |
| **Max Targets** | variable | Cap on hits, nearest first. `0` or less = uncapped. |
| **Offset X / Y / Z** | float | Local-frame offset. |

---

## Values

Runtime-evaluated numbers. Any value node can be marked **Global**, which stores it on the ability or
effect root under `globalValues` so it can be referenced as `@{id}`.

| Node | Returns | Fields |
|---|---|---|
| `Value.Flat` — **Flat Value** | A constant number. | **Value** (float) |
| `Value.Range` — **Range Value** | A random number between min and max, re-rolled on every evaluation. Parts: `min`, `max`. | **Min**, **Max** (float) |
| `Value.Chance` — **Chance Value** | The number of successes when rolling against **Chance**. A chance above 1 buys an extra roll per whole `1.0` — handy for crit-style multi-procs. Part: `chance`. | **Chance** (float) |
| `Value.Formula` — **Formula Value** | An expression over `$N` slots into the variables list. Operators `+ - * / ( )` and unary minus. Usually written for you by the `${...}` syntax. | **Formula** (string, default `$0`), **Variables** (variableList) |
| `Value.Ref` — **Global Ref** | Another root-level global value, by id. Forwards named parts. | **Value ID** (string) |
| `Value.HP` — **HP Value** | HP read from the chosen subject. | **Source**, **Mode** (`ValueCurrent` / `ValueMax` / `ValueMissing` / `PercentCurrent` / `PercentMissing`), **Percent** (multiplier, `1.0` = 100%). Part: `percent`. |
| `Value.Resource` — **Resource Value** | A resource pool read from the chosen subject. | **Source**, **Resource** (enum `ResourceType`), **Percent**. Part: `percent`. |
| `Value.Attribute` — **Attribute Value** | An attribute read from the chosen subject. `Caster` and `Root` are equivalent here — attributes always resolve through the root source. | **Source**, **Type** (`Preset`/`Custom`), **Attribute** (enum or string), **Percent** |
| `Value.EffectCount` — **Effect Stacks Value** | Number of stacks of an effect carried by the chosen subject. | **Source**, **Effect** (effectRef), **Applyer Source Filter** |
| `Value.EffectCastVariable` — **Effect Cast Variable** | A cast variable stored on an effect the subject carries (`0` when missing). | **Source**, **Effect**, **Variable** (string), **Applyer Source Filter** |
| `Value.EffectAuraTargetsCount` — **Effect Aura Targets Count** | Number of subjects an aura effect currently tracks. | **Source**, **Effect**, **Applyer Source Filter**, **Action Index** (`>= 0` = that exact action, must be an aura; `-1` = the first aura) |
| `Value.AbilityCharges` — **Ability Charges** | Current charges of the ability being cast. | — |
| `Value.TargetsCount` — **Targets Count** | Number of targets in the current list; `1` when the cast is not multi-target. | — |
| `Value.CastVariableValue` — **Cast Variable Value** | A cast variable as a number (`0` when missing). | **Variable** (string) |
| `Value.MinOf` — **Min Of** | The smaller of two nested values; a missing input counts as 0. Parts: `var1`, `var2`. | **Var 1**, **Var 2** (ports) |
| `Value.MaxOf` — **Max Of** | The larger of two nested values; a missing input counts as 0. Parts: `var1`, `var2`. | **Var 1**, **Var 2** (ports) |

---

## Conditions

Used by ability activation, executor gates and `Action.DoWithCondition`.

| Node | Passes when | Fields |
|---|---|---|
| `Condition.AllOf` — **All Of** | every sub-condition passes. An empty list passes. | **Sub-Conditions** (conditionList) |
| `Condition.AnyOf` — **Any Of** | at least one sub-condition passes. An empty list passes. | **Sub-Conditions** (conditionList) |
| `Condition.OfCaster` — **Of Caster** | the inner condition passes against the **caster** instead of the target. Fails when the source has no caster subject. | **Condition** (port) |
| `Condition.TargetEffect` — **Target Has Effect** | the target carries (or lacks) the effect. Fails when there is no target. | **Effect** (effectRef), **Must Have** (bool, default `true`), **Applyer Source Filter** |
| `Condition.TargetHasFlag` — **Target Has Flag** | the target carries (or lacks) the flag. Fails when there is no target. | **Type** (`Preset`/`Custom`), **Flag**, **Must Have** (bool) |
| `Condition.TargetHP` — **Target HP** | the target's HP compares as specified. Fails when there is no target. | **Compare** (`Less`, `LessOrEqual`, `Greater`, `GreaterOrEqual`, `Equal`, `NotEqual`; default `LessOrEqual`), **Value Mode** (`Absolute` = raw HP / `Percent` = percent of max, `0..100`; default `Percent`), **Threshold** (variable, default `50`) |
| `Condition.TargetResource` — **Target Resource** | a resource pool on the target compares as specified. Fails when there is no target. | **Resource** (enum), **Compare**, **Value Mode**, **Threshold** |
| `Condition.TargetsCount` — **Targets Count** | the number of targets in the current list compares as specified. A single target counts as 1. | **Compare** (default `GreaterOrEqual`), **Count** (variable, default `1`) |
| `Condition.TargetFilter` — **Target Filter** | the target matches (or does not match) the filter. An empty filter passes. | **Target Categories / Relations** + match modes, **Allow** (bool — on: must match, off: must **not** match) |

---

## Target Collectors

Build a new set of targets during the cast, for `Action.TargetsCollect`.

Shared:

| Field | Kind | Default | Meaning |
|---|---|---|---|
| **Include Initial Target** | bool | `true` | Keep the incoming target in the result. `AreaSubject` puts the initial subject first, `RngPositions` puts the initial target position first, `ChainSubject` starts the chain from it. |

### `TargetCollector.AreaSubject`

Collects the entities inside an area and turns them into a new target list. Sorting happens before the
**Max Targets** cut; the reference point is the incoming targeting's position.

| Field | Kind | Default | Meaning |
|---|---|---|---|
| **Area** | port (ActionArea) | — | Area searched. Nothing is collected when it is empty. |
| **Targeting Type** | enum | `Subject` | What the collected entities become. `Subject` — a multi-subject list. `Position` — each entity's position. `DirectionFixed` — the direction to each entity, each keeping the query origin. `DirectionCaster` — the same directions without stored origins. |
| **Sorter** | port (TargetSorter) | — | Order applied before the cut. Empty = area order. |
| **Max Targets** | variable | `-1` | Keeps only the first N targets after sorting. `-1` = unlimited. |

### `TargetCollector.RngPositions`

Samples random points inside the area shape (XZ plane) and turns them into a list of position targets.
Entities in the area are ignored.

| Field | Kind | Default | Meaning |
|---|---|---|---|
| **Area** | port (ActionArea) | — | Shape the points are sampled in. Empty result when unset. |
| **Count** | variable | `1` | How many points to produce, including the initial target position when it is kept. Clamped to [`max_action_iterations`](Core-And-Config#api). |
| **Allow Repeats** | bool | `true` | Off: retries up to 16 times per point to avoid picking a spot already in the list. |
| **Sorter** | port (TargetSorter) | — | Order applied to the sampled points. Empty = sample order. Sorters that do not support positions (e.g. Health) leave them alone. |

### `TargetCollector.ChainSubject`

Builds a chain of subjects, hopping a circle from each link to the next one in range. Stops early when no
new candidate is found.

| Field | Kind | Default | Meaning |
|---|---|---|---|
| **Radius** | variable | `0` | Search radius around each link. |
| **Chain Count** | variable | `1` | Maximum number of hops. Total targets = chain count + 1 when the initial target is kept. Clamped to [`max_action_iterations`](Core-And-Config#api). |
| **Sorter** | port (TargetSorter) | — | Orders the candidates around each link — the first one not yet chained becomes the next link. Empty = area order. |

---

## Target Sorters

Reorder a multi-target list in place. A sorter that does not fit the list's element kind leaves it
unchanged.

| Node | Orders by | Supports | Fields |
|---|---|---|---|
| `TargetSorter.Distance` — **Distance Sorter** | distance from the reference point | subjects, positions, fixed-direction entries. **Not** raw direction vectors. | **Ascending** |
| `TargetSorter.Health` — **Health Sorter** | current HP, or the current/max ratio with **By Percent** (`0` when max ≤ 0) | subjects only | **Ascending**, **By Percent** |
| `TargetSorter.Random` — **Random Sorter** | nothing — shuffles the list | every target kind | *(no Ascending)* |

**Ascending** on: lowest score first. Off: highest first. Equal scores keep their current order.

---

## Attribute Modifiers

Placed in `EffectAction.Constant`'s **Modifiers** list. Both load into a `CAttributeModifier` — there is
no runtime subclass. The modifier carries a baked value; your subject decides how it is applied.

| Node | Id form | Fields |
|---|---|---|
| `Modifier.Preset` — **Preset Modifier** | picked from the `Attributes` enum | **Attribute** (enum), **Value** (variable) |
| `Modifier.Custom` — **Custom Modifier** | free-form string, always an `AFID(string)` | **ID** (string), **Value** (variable) |

Stack scaling goes in the value expression: `${ @{per_stack} * &{StacksCount} }`.

---

## Costs

### `Cost.Resource`

Requires the caster to hold at least this much of a resource.

| Field | Kind | Default | Meaning |
|---|---|---|---|
| **Resource** | enum `ResourceType` | `""` | Which resource pool. |
| **Value** | int | `0` | Required amount. |

Checked by `IAbilityCasterHost.CheckAbilityCost` before the cast; paid by `BurnAbilityCost`, called when
the cast commits (ability's **Burn Cost On Activation**) or from `Action.AbilityBurnCost`.

---

## Cooldowns

A cooldown decides when the ability becomes available again.

### `Cooldown.Timer`

One timer that runs down after the ability is used.

| Field | Kind | Default | Meaning |
|---|---|---|---|
| **Period (ms)** | int | `0` | Cooldown length. |

### `Cooldown.Charges`

A pool of charges that refills over time. The ability stays usable while it has charges left.

| Field | Kind | Default | Meaning |
|---|---|---|---|
| **Activation Behaviour** | enum | `ContinueCooldown` | `ContinueCooldown` — keep the running refill on use. `InterruptCooldown` — stop it. |
| **Cooldown Type** | enum | `StartOnActivate` | When the refill starts: on the first use, when the last charge is spent (`StartOnDepleted`), or never (`Manual` — restored by hand with `Action.AbilityAddCharges`; the ability stays blocked at zero charges until something does). |
| **Restore Type** | enum | `OneByOne` | `OneByOne` — one period restores one charge. `AllAtOnce` — one period restores all of them. |
| **Max Charges** | int | `1` | Maximum number of charges. |
| **Charge Cooldown (ms)** | int | `0` | One refill period. Must be `> 0` for a timed cooldown. |
| **Charge Use Delay (ms)** | int | `0` | Lockout between two uses. The ability stays unavailable until it passes. |

---

## Entity Spawners

A spawner decides where and how a spawned entity appears.

Shared:

| Field | Kind | Default | Meaning |
|---|---|---|---|
| **Initial Rotation** | enum | `Default` | Facing of the spawned entity. `Default` — none (identity). `AimFromCaster` — along the source's creation direction. `AimToTarget` — from the spawn position towards the targeted subject, falling back to the targeting's position; when the target sits on the spawn point it uses the caster's facing instead, and identity when there is no targeting. |

### `EntitySpawner.Source`

Spawns at the source's creation point — muzzle, hand, spell origin. Falls back to `Vector3.zero` when the
cast has no source.

### `EntitySpawner.Position`

Spawns at an anchor point plus an offset.

| Field | Kind | Default | Meaning |
|---|---|---|---|
| **Anchor** | enum | `Caster` | What the offset is relative to: `Target` — the targeted subject, `Caster` — the source's entity, `Position` — raw world coordinates. |
| **Offset X / Y / Z** | float | `0` | For `Caster`/`Target`, transformed into the anchor's local frame. For `Position`, used as world coordinates. A `Target` anchor with no subject falls back to the targeting's position and **ignores the offset**. |

---

## Entity Configs

The built-in schema declares **no concrete** `EntityConfig` nodes — every project's entities are
different. The abstract base contributes one field:

| Field | Kind | Meaning |
|---|---|---|
| **Prefab (Resources path)** | resourcePath | Path under `Resources/`, loaded with `Resources.Load<GameObject>()`. The spawned prefab must expose `IAbilityEntity`. |

Add your own under the `EntityConfig` category in your project schema — see
[Entities](Entities) and [Schema Reference](Schema-Reference).

---

## Animation Actions

A polymorphic category for Animator actions (SetTrigger / Play / CrossFade / ...). Not part of the
built-in schema: the whole family — the `AnimationAction` category, the abstract `_AnimationActionBase`,
the concrete nodes and the **Animation** action's `nodeList` port (`"category": "AnimationAction"`) —
ships with the Demo3P project schema (`Examples/Demo3P/Resources/Abilities/d3p_schema.afschema`) and
loads into `D3PAbilityAnimationAction` subclasses.

Treat them as a worked example of adding a whole node family from a project schema, with no editor code.

---

## Info block

Display data for an ability or effect. Read by your UI, never by the cast logic.

| Field | Kind | Default | Meaning |
|---|---|---|---|
| **Display Name** | string | `""` | Name shown to the player. Used as a localization key when a text provider is set. |
| **Description** | string | `""` | Player-facing description. Supports `@{}` / `#{}` tokens; has a `[?]` help button. |
| **Advanced Description** | bool | `false` | Marks the description as caster-aware, so your UI renders it with the caster's values. |
| **Icon** | spritePath | `""` | Resources path of the icon sprite. |

---

## See also

- [Ability Graph Editor](Ability-Graph-Editor)
- [Schema Reference](Schema-Reference)
- [Values & Variables](Values-And-Variables)
- [Enums & Result Codes](Enums-And-Result-Codes)
