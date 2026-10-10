# Abilities & Library

Three types, three lifetimes:

| Type | How many | Lifetime |
|---|---|---|
| `CAbilityLibrary` | one | while a core is loaded |
| `CAbilityInfo` | one per ability id | while the library is loaded |
| `CAbility` | one per owner | while that owner knows the ability |

```mermaid
flowchart LR
    lib["CAbilityLibrary"] --> info["CAbilityInfo (id 42)"]
    info --> tmpl["CAbility template"]
    tmpl -.->|CreateAbilityInstance| a1["CAbility (player)"]
    tmpl -.->|CreateAbilityInstance| a2["CAbility (npc)"]
```

---

## `CAbilityLibrary`

Runtime container for everything the `.aflibrary` declared. Plain class, owned by `AbilityForgeCore`,
reachable app-wide through `CAbilityLibrary.Instance`.

| Member | Description |
|---|---|
| `static CAbilityLibrary Instance` | The active library, or `null`. The first `null` read logs an error naming the missing setup step (once per "nothing loaded" state). |
| `static CAbilityLibrary Load(string resourcePath)` | Replaces the active library from `Resources/{path}`. Called by `AbilityForgeCore.LoadConfig`. Throws only when the load fails wholesale, and then leaves nothing published. |
| `static void Unload()` | Clears and drops the active library, destroying everything it loaded. |
| `CAbilityInfo FindAbilityByID(uint abilityID)` | Ability info, or `null`. |
| `CAbilityEffectInfo FindEffectByID(uint effectID)` | Effect info, or `null`. |
| `IReadOnlyCollection<CAbilityInfo> Abilities` / `IReadOnlyCollection<CAbilityEffectInfo> Effects` | Everything loaded — a spell list, an editor tool. Order is unspecified; look up by id when it matters. |

Effects load **before** abilities, because abilities reference them by id. Every entry is `Initialize()`d
on load: ids are resolved, the required-caster-attribute set is collected, and the first resource cost is
cached for UI.

A broken entry costs only itself: a malformed entry is reported and skipped, a duplicate id keeps the
first entry (with a warning), and an entry whose `Initialize()` throws is dropped with an error.

> **(!)** `Unload` — and so a reload or a config switch — is a world reset. Ability instances in
> spellbooks and effects on subjects share their actions, costs and conditions with the library being
> destroyed: anything still alive goes inert (its actions do nothing, `GetInfo()` returns `null`). Shut
> casters and subjects down first.

Statics reset when entering play mode, so a stale library never leaks between sessions.

---

## `CAbilityInfo`

The single live copy of one ability. **This is what your UI should hold on to.**

| Member | Description |
|---|---|
| `uint Id` | Ability id. |
| `string InternalName` | Authoring name. |
| `string DisplayName` | Display name, resolved through `CAbilityText` (localization-aware). |
| `string Description` | Raw description **template**, resolved through `CAbilityText`. Run it through `CAbilityDescriptions` to get final text. |
| `string DisplayNameKey` / `DescriptionKey` | The **authored** values — a localization key when a provider is set. For editor tooling and export. |
| `Sprite Icon` | Icon loaded from `Resources/{icon path}`. |
| `bool AdvancedDescription` | The description was authored for caster-aware rendering — prefer `GetAbilityDescription(info, caster, target)`. |
| `CAbility Ability` | The template instance. Do not hand this to a caster — clone it. |
| `AFID ResourceCostType` / `int ResourceCostValue` | The ability's **first** resource cost, cached for hotbars. |
| `IReadOnlyCollection<AFID> RequiredCasterAttributes` | Every caster attribute this ability can read. Used for attribute snapshotting. |
| `CAbility CreateAbilityInstance()` | Clones the template. This is what `CAbilityCaster.AddNewAbility` calls. **The caller owns the clone** and must `Object.Destroy` it — a caster does this for its spellbook, anything else has to do it itself. |
| `CAbilityValue GetGlobalValue(AFID id)` | Resolves an ability-level global value; used by `Value.Ref` through the cast. |
| `List<CAbilityCost> GetCosts()`, `GetRangeMin()`, `GetRangeMax()`, `GetCooldown()`, `GetTargetingType()`, `GetTargetFilter()` | Pass-throughs to the template, for UI and pre-checks. |

Global values live on the **info**, not on `CAbility`, because the info is the one-and-only live copy per
ability while `CAbility` templates get cloned.

---

## `CAbility`

Definition + per-owner instance. In its current form it is mostly a **data container**: the actual work is
delegated to the executor chain and the action lists, and the cooldown is driven by `CAbilityCaster`.

### Authored data

| Field | Graph field | Meaning |
|---|---|---|
| `_id` | **ID** | Unique ability id. |
| `_name` | **Internal Name** | Authoring name. |
| `_costs` | **Cost** | Cost list. Checked by `IAbilityCasterHost.CheckAbilityCost`. |
| `_burnCostOnActivation` | **Burn Cost On Activation** | Pay the cost list when the cast commits. Default `true`; off = pay it with `Action.AbilityBurnCost`. |
| `_rangeMin` / `_rangeMax` | **Range Min / Max** | Range gate. `0` = unlimited. |
| `_cooldown` | **Cooldown** | Polymorphic `CAbilityCooldown`. `null` = no cooldown. |
| `_affectGCD` | **Affect GCD** | Whether this ability starts and respects the global cooldown. |
| `_targetingType` | **Targeting Type** | The targeting subtype a caller must supply. |
| `_targetFilter` | **Target Categories / Relations** | The base target filter — the cast's original filter. |
| `_activationCondition` | **Activation Condition** | Checked once, before the cast starts. The only condition checked before GCD, cost and cooldown are spent — see [Ability Caster](Ability-Caster#casting). |
| `_onActivatedActions` | **On Activated** | Run immediately after the checks pass. |
| `_executorTemplate` | **Executor** | Root of the executor chain. `null` = instant ability. |
| `_onFinishedActions` | **On Finished** | Run when the chain completes or breaks. |
| `_info` | — | Back-reference to the owning `CAbilityInfo`. |

### Methods

| Method | Description |
|---|---|
| `uint GetID()` / `string GetName()` | Identity. |
| `List<CAbilityCost> GetCosts()` | Cost list. |
| `bool GetBurnCostOnActivation()` | Whether the caster pays the costs on commit. |
| `float GetRangeMin()` / `GetRangeMax()` | Range gate. `0` max = unlimited. |
| `CAbilityCooldown GetCooldown()` | The configured cooldown object. |
| `bool GetAffectGCD()` | GCD participation. |
| `AFID GetTargetingType()` | Expected targeting subtype. |
| `CTargetFilter GetTargetFilter()` | Base target filter. |
| `bool CheckConition(CAbilityCast)` | Evaluates the activation condition. `true` when there is none. (The method name is spelled this way in code.) |
| `void OnAbilityActivated(CAbilityCast)` | Runs the **OnActivated** list. |
| `void OnAbilityFinished(CAbilityCast, bool isSuccess)` | Runs the **OnFinished** list. |
| `bool GetExecutor(CAbilityCast, out CAbilityExecutor)` | Walks the chain and returns the first executor whose condition passes, **as a clone**. `false` only when a failed condition with `BREAK` aborts the whole chain. `true` with a `null` out means "instant ability". |
| `void OnAbilityCooldownEnd()` | Hook called by the caster when this ability's cooldown expires. Empty by default. |
| `CAbilityInfo GetInfo()` / `SetInfo(info)` | Owning info. |
| `void CollectRequiredCasterAttributes(HashSet<AFID>)` | Walks actions and the executor chain to gather every caster attribute the ability reads. |
| `void LoadJson(JObject)` | Loads the authored data. Override in a subclass to add your own fields. |

All of these are `virtual` — subclass `CAbility`, tag it with `[CAbilityComponent("MyAbility")]`, and add
a matching node to your schema if you need per-ability data or behaviour of your own.

> **(!)** `_onActivatedActions` and `_onFinishedActions` are **shared by reference** between the template
> and every cloned instance. Do not mutate them at runtime unless that is exactly what you want.

---

## Costs

```csharp
public abstract class CAbilityCost : ScriptableObject
```

An ability can carry several. The only built-in kind:

| Type | Graph node | Fields |
|---|---|---|
| `CAbilityCost_Resource` | `Cost.Resource` | **Resource** (`ResourceType` enum), **Value** (int) |

Costs are **checked** by `IAbilityCasterHost.CheckAbilityCost` before the cast, and **paid** by
`IAbilityCasterHost.BurnAbilityCost` — which the base `CAbilitySubjectCaster` leaves as a no-op. When
payment happens is set per ability:

- **Burn Cost On Activation** on (default) — `CAbilityCaster` pays when the cast commits, right after the
  **On Activated** actions. Right for most abilities: an instant nuke, a cast that is paid up front.
- off — the caster never pays; trigger the payment from the graph with `Action.AbilityBurnCost`, placed at
  the point in the cast where the cost should actually be spent (at the end of a channel for a slow spell,
  on every tick of a stream). Leave the action out and the cost is a pure gate: checked, never paid.

Custom cost types: derive from `CAbilityCost`, tag with `[CAbilityComponent("...")]`, add a schema node
under the `Cost` category, and handle it in your host's `CheckAbilityCost` / `BurnAbilityCost`.

---

## Cooldowns

See [Ability Caster](Ability-Caster#cooldowns) — the cooldown object lives on the caster's `CAbility`
instance, and the caster ticks it.

`CAbilityCooldown` API:

| Member | Description |
|---|---|
| `State GetState` | `Inactive` / `Active`. Raw timer state — not the usability answer. |
| `bool Check()` | Can the ability be used right now? |
| `bool IsIdle()` | Is there nothing left to tick? Drives when the caster stops updating it and raises `AbilityCooldownEnd`. |
| `void Activate()` | Called on commit. |
| `void Update(long nowMS)` | Ticked by the caster with the current absolute time (`AbilityTime.NowMs`). Cooldowns store end times, not time left. |
| `int GetTime()` | Total cooldown time. |
| `int GetTimeLeft()` | Remaining time. |
| `void SetTime(int ms)` | Override the total, on types that expose a single period. |

---

## See also

- [Ability Caster](Ability-Caster)
- [Executors](Executors)
- [Values & Variables](Values-And-Variables) — global values
- [Node Reference](Node-Reference) — `Ability.Base`, `Cost.Resource`, `Cooldown.*`
