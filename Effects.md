# Effects

An **effect** is persistent state applied to a subject: a buff, a debuff, a DoT, an aura, a marker. It has
its own timer, its own stacks, its own cast props, and a list of **effect actions** that give it ongoing
behaviour.

Effects mirror abilities structurally:

| Ability side | Effect side |
|---|---|
| `CAbilityInfo` — one live copy per id | `CAbilityEffectInfo` — one live copy per id |
| `CAbility` — cloned per owner | `CAbilityEffect` — cloned per **application** |
| Executor chain | Effect actions (periodic / constant / aura) |

---

## `CAbilityEffectInfo`

The library entry. Hold this for UI and lookups.

| Member | Description |
|---|---|
| `uint Id` | Effect id. |
| `string DisplayName` / `string Description` | Display text, resolved through `CAbilityText`. |
| `string DisplayNameKey` / `DescriptionKey` | The **authored** values — a localization key when a provider is set. |
| `Sprite Icon` | Icon from `Resources/`. |
| `AFID Variant` | `Positive` / `Negative` / `Neutral` / `Special` — drive buff-bar tinting with it. |
| `bool IsSingleSourceEffect` | Only one source at a time can hold this effect on a subject. |
| `bool AdvancedDescription` | The description was authored for caster-aware rendering. |
| `CAbilityEffect Effect` | The template. |
| `long GetDuration()` | Authored duration, for tooltips. |
| `IReadOnlyCollection<AFID> RequiredCasterAttributes` | Attributes this effect can read. |
| `CAbilityValue GetGlobalValue(AFID)` | Effect-level global values (`@{name}`). |
| `CAbilityEffect CreateEffectInstance()` | Clones the template. Called by `Action.EffectApply`. |

`CAbilityEffectInfo` is also what a GUI needs for a buff bar: icon, name, variant, and — via the live
`CAbilityEffect` on the subject — remaining duration and stack count.

---

## `CAbilityEffect`

A live instance on one subject.

### Identity & classification

| Field | Graph label | Meaning |
|---|---|---|
| `_effectID` | **ID** | Effect id. |
| `_effectClass` | **Class** | Classification for bulk removal (`Magic`, `Poison`, `Curse`, ...). Your `EffectClass` vocabulary. |
| `_effectVariant` | **Variant** | `Neutral` / `Positive` / `Negative` / `Special`. Bindable. |
| `_isSingleSourceEffect` | **Single Source** | When `true`, only one source can hold this effect on a subject at a time; a second applyer replaces the first. When `false`, several casters can each keep their own instance. |

### Duration

| Field | Graph label | Meaning |
|---|---|---|
| `_effectTimer` | **Timer** | A [`CAbilityTimer`](Executors#timers) — duration plus tick scheduling. The effect expires when its timer does. **No timer at all expires the effect on its first update** — give an infinite effect (passive, aura, marker) a timer with a duration of `0` or less. |
| `_additionalDurationMax` | **Additional Duration Max (ms)** | How much duration `Action.EffectAddDuration` may add in total. `< 0` = no limit (the default), `0` = cannot add at all, `> 0` = budget in ms. |

`AddEffectDuration(int ms, bool overMax = false)` prolongs (or, with a negative value, shortens) the
effect, clamped by that budget. The applied delta is forwarded to the timer. Pass `overMax: true` — the
action's **Over Maximum** flag — to skip the budget: the full time is applied even when
`_additionalDurationMax` is `0`, and `_additionalDuration` may grow past a positive budget.

> The budget bounds `_additionalDuration`, the *running total* of every add so far, not each single call.
> A shortening call gives budget back. Set the field to `0` on effects whose duration must stay exactly
> what the timer says.

A refresh with the `Timer` flag restarts the effect from its configured duration, for every timer type:
time added before the refresh is dropped and `_additionalDuration` goes back to `0`, so the full budget is
available again.

### Stacking

| Field | Graph label | Meaning |
|---|---|---|
| `_stackingType` | **Stacking Type** | `None`, `Common`, `Individual`. |
| `_stacksCountMax` | **Max Stacks** | Cap. Negative = uncapped. |
| `_stacksCountInitial` | **Initial Stacks** | Stacks on first application. |
| `_expireOnZeroStacks` | **Expire On Zero Stacks** | When `true`, the effect ends as soon as stacks reach 0: the subject removes it on its next update. Only **On Remove** fires — **On Expire** does not. |

| Stacking type | Behaviour |
|---|---|
| `None` | No stacks. Stack actions leave it unchanged; a stack-remove destroys it outright. |
| `Common` | One shared stack count and one timer — the classic "refresh and stack" debuff. |
| `Individual` | Each stack carries its own end time. Older stacks expire one by one (FIFO) while the effect lives on. |

Whenever the count changes, the effect writes `&{StacksCount}` into its stored cast props.

The four value actions (`Action.ApplyDamage`, `ApplyHealing`, `ResourceRestore` and `ResourceBurn`) already
multiply their value by it through their **Modify Value By Stacks** flag, which is on by default. A
stacking DoT needs no formula: a **Damage** of `@{tick_damage}` deals `tick_damage × stacks`. Any other
value expression has to scale with the count explicitly:

```
${ @{power_per_stack} * &{StacksCount} }
```

Use one or the other. If a value action's expression already uses `&{StacksCount}`, turn its **Modify
Value By Stacks** off. Otherwise the stacks apply twice, and 3 stacks deal 9×.

| Method | Description |
|---|---|
| `int AddStacks(int count)` | Adds, capped at max. No-op for `None`. Timer is **not** refreshed. Returns the new count. |
| `int RemoveStacks(int count)` | Removes; `count < 0` removes all. Returns the remaining count — the caller destroys the effect at `<= 0`. |
| `int GetStacksCount()` | Current count. |

### Action lists

| List | Runs |
|---|---|
| **On Apply** | when the effect lands on the subject |
| **On Expire** | when its timer runs out |
| **On Remove** | when it is taken off the subject, for any reason |
| **Effect Actions** | ongoing behaviour — see below |

> **Expire and remove are different.** An effect whose timer runs out fires **On Expire**, then the
> subject removes it and **On Remove** fires too. An effect dispelled early, or ended by running out of
> stacks, fires only **On Remove**.

### Lifecycle

| Method | Called by | What happens |
|---|---|---|
| `InitEffect(cast)` | `Action.EffectApply`, before the event is sent | Forks the applying cast; repoints its ability id and globals container at this effect; captures the applying source and wraps it in a `CAbilitySource_Effect`; inits the timer; resets the targeting and filter; inits every effect action and subscribes it to the lifecycle events. |
| `OnApplied(subject)` | the subject, on `ApplyEffect` | Binds the subject, starts the timer, sets initial stacks, makes the subject the cast's original targeting (no filter), runs **On Apply**. |
| `OnRefreshed(refresh)` | the subject, on `RefreshEffect` | Applies the refresh flags — see below. |
| `UpdateEffect(now)` | the subject, each frame | Expires individual stacks, ticks the timer, returns the new state. |
| `OnTick()` | the timer | Fans out to every effect action's `OnTick`. |
| `OnExpire()` | the timer | Runs **On Expire**, marks `Expired`, notifies effect actions, raises `OnExpiredEvent`. |
| `OnRemoved()` | the subject | Runs **On Remove**, marks `Removed`, notifies effect actions, then stops the timer and drops every event subscription — nothing runs on the instance afterwards. The subject destroys it. |

States: `Inactive → Active → Expired → Removed`.

### Refresh flags

`EEffectRefresh` is a flags enum; `Action.EffectApply` (policy `Refresh`) and `Action.EffectRefresh` pick
which parts to refresh:

| Flag | Effect |
|---|---|
| `Timer` | Restart start/end time from the effect's own config and the merged cast props. Drops time added by `AddEffectDuration` and restores its budget. The tick schedule is kept. |
| `CastProps` | Merge the incoming cast props (snapshot + cast variables) into the stored ones. |
| `AddStack` | Add stacks, if the effect is stackable: one from `Action.EffectApply` / `CAbilityCaster.ApplyEffect`, **Additional Stacks** from `Action.EffectRefresh` (where `0` adds none). |
| `ResetTickPhase` | Restart the tick schedule from now: the next tick is one full period away. A tick that is already overdue fires first. |

Default in the graph: `["Timer", "CastProps"]`.

Order matters and is fixed: cast props merge first, then stacks, then the timer, then the tick phase — so
the refreshed timer sees the merged props, and a reset phase uses the refreshed period.

`Timer` extends the effect; it does not move its ticks. A DoT with a 1 s period that an aura re-applies
every 0.5 s keeps ticking once per second. Add `ResetTickPhase` only when a refresh should also push the
next tick a full period away — with it, an effect refreshed more often than its period never ticks.

### Reading a live effect (for UI)

| Member | Description |
|---|---|
| `IAbilitySubject Entity` | Who carries it. |
| `EEffectState GetState()` | Current state. |
| `long GetStartTime()` / `GetEndTime()` / `GetDuration()` | Timer bounds (ms, `AbilityTime` clock). |
| `int GetStacksCount()` | Stacks. |
| `CAbilityEffectInfo GetInfo()` | Display data. |
| `CAbilitySource GetEffectSource()` | Who applied it (stable across refreshes). |
| `AFValue GetStoredCastVariable(AFID, def)` | A cast variable from its stored props. |
| `int GetAuraTargetsCount(int actionIndex)` | Tracked targets of an aura action. `-1` = the first aura. |
| events | `OnAppliedEvent`, `OnRemovedEvent`, `OnExpiredEvent`, `OnTickEvent`, `OnEffectStacksCountChangedEvent`, `OnUpdateEvent` |

---

## Effect actions

`CAbilityEffectAction` is ongoing behaviour hooked into the effect's lifecycle. An effect can carry
several.

Hooks: `InitAction`, `OnApplied`, `OnRefreshed`, `OnTick`, `OnEffectStacksCountChanged`, `OnExpire`,
`OnRemoved`, `Update(currentTime)`.

### `EffectAction.Periodic`

Runs an action list on every effect **tick**. The tick rate comes from the effect's timer.

| Field | Meaning |
|---|---|
| **On Tick** | Actions run on the effect's entity each tick. |

DoTs, HoTs, periodic resource drain.

### `EffectAction.Constant`

Applies `CAttributeModifier` instances while the effect is active.

| Field | Meaning |
|---|---|
| **Modifiers** | List of `Modifier.Preset` / `Modifier.Custom` nodes. |

- **On apply** — each valid modifier is baked and handed to `subject.AddAttributeModifier`.
- **On refresh or stack change** — re-baked; if the value changed, `UpdateAttributeModifier` fires.
- **On remove** — `RemoveAttributeModifier` fires for each.

Stack scaling belongs in the modifier's value expression, not a flag.

### `EffectAction.Aura`

An area around the effect's owner, re-queried on a period, with enter/exit/tick actions.

| Field | Meaning |
|---|---|
| **Area** | The shape sampled, centred on the carrier. |
| **Target Categories / Relations** + match modes | The aura's own query filter. Effect-level, passed as an override — it does not push a cast scope. |
| **Query Period (ms)** | Re-sample interval. `< 0` = use the core config's `AuraDefaultQueryPeriod` (`1000` while no config is loaded). `0` = query once, on apply, and never again. |
| **On Enter** | Per subject entering the tracked set. Also fires for everyone already inside at apply time, and re-fires on re-entry. |
| **On Exit** | Per subject leaving. Also fires for everyone still tracked when the effect expires or is removed. |
| **On Tick** | Per tracked subject, on each effect tick. |

Aura actions run through the effect's **own source** — a `CAbilitySource_Effect` whose root is the
original caster. That is what makes the standard pattern work:

```
Aura effect on the paladin
├─ On Enter → Action.EffectApply("Blessing")          (source root = paladin)
└─ On Exit  → Action.EffectRemoveByID("Blessing",
                 applyerSourceFilter: SameRoot)        (removes only the paladin's blessing)
```

Every subject that got **On Enter** gets exactly one **On Exit**, even when an enter, exit or tick action
ends the aura itself (removes its effect, drains its stacks). The current pass stops at that point, and
the effect's expire/remove fires the exits for everyone entered so far. Within a pass,
`GetAuraTargetsCount` is live: an enter action already sees the subjects entered before it.

---

## Applying an effect

`Action.EffectApply` resolves the target, then:

```mermaid
flowchart TD
    A["same-source instance present?<br/>(HasEffect with applyerSourceFilter)"] -- yes --> B["on-exists policy"]
    B --> B1["DoNothing → skip"]
    B --> B2["Replace → full-remove, then add new"]
    B --> B3["Refresh → refresh per flags"]
    A -- no --> C{"any instance at all?"}
    C -- no --> D["add new"]
    C -- "only from another source" --> E{"single-source effect?"}
    E -- yes --> F["Replace/Refresh both force-replace<br/>with the current source"]
    E -- no --> G["add a second instance"]
```

Applying an effect straight to a caster, outside the ability flow, runs the same policy (applyer matched by
`SameRoot`). The shared decision is `CActionEffectApply.ResolveOnExists`.

```csharp
caster.ApplyEffect(effectID);                                // self-target; refreshes an existing instance
caster.ApplyEffect(effectID, onExists: EOnEffectExists.Replace);
```

---

## See also

- [Ability Subjects](Ability-Subjects) — the subject's effect bookkeeping
- [Cast Context & Sources](Cast-Context-And-Sources#applyer-source-filter)
- [Values & Variables](Values-And-Variables) — stack scaling, modifiers
- [Node Reference](Node-Reference) — `Effect.Base`, `EffectAction.*`, `Action.Effect*`
