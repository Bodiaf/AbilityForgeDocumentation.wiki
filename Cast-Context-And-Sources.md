# Cast Context & Sources

## `CAbilityCast`

The live state of **one** ability use. It is a temporary data container and the bridge between the ability
and the caster: it is created by `CAbilityCaster.UseAbility`, threaded through every action, value,
condition and executor of that cast, and dropped when the cast ends.

It holds:

| Member | Description |
|---|---|
| `uint abilityID` | Id of the ability (or effect) this cast belongs to. |
| `CAbilitySource source` | Who cast it. See [Sources](#cabilitysource). |
| `IAbilityGlobalsContainer globalsContainer` | Resolves `@{name}` global values — the `CAbilityInfo` or `CAbilityEffectInfo`. `GetGlobalValue(AFID)` reads through it (`null` without a container). |
| `Dictionary<AFID, AFValue> castVariables` | Mutable per-cast variables, written and read by actions. |
| *targeting layers* | Current target(s) and target filter: scopes, cast layer, original. See [below](#targeting-and-filter). |
| *caster attribute snapshot* | Frozen attribute values, when snapshotting is enabled. |

### Cast variables

Scratch memory for one cast: a crit result, a running total, a picked target count. Referenced everywhere
as `&{name}`.

| Method | Description |
|---|---|
| `void SetCastVariable(AFID id, AFValue value)` | Set (overwrite). |
| `bool HasCastVariable(AFID id)` | Presence test. |
| `AFValue GetCastVariable(AFID id, AFValue def = default)` | Read with a fallback. |
| `bool RemoveCastVariable(AFID id)` | Delete. |
| `void AddToCastVariable(AFID id, float delta, bool addIfNotExists = true)` | Numeric add. |

Graph nodes: `Action.CastVarSet`, `Action.CastVarModify`, `Action.CastVarDelete`,
`Value.CastVariableValue`.

The system writes one itself: **`StacksCount`**, set on an effect's stored cast props whenever a stackable
effect's stack count changes. The damage, healing and resource actions multiply their value by it on their
own (**Modify Value By Stacks**, on by default). Other expressions scale with it explicitly:
`${ @{power_per_stack} * &{StacksCount} }`.

The multitarget nodes write two more for their child actions and remove them afterwards:
**`MultitargetCount`** (`Action.MultitargetApplyForEach` and `Action.MultitargetApplyAndCycle`: number of
targets in the list) and **`MultitargetIndex`** (`Action.MultitargetApplyForEach` only: 0-based index of the
current target). They are plain cast variables, so a nested multitarget node or a `CastVarSet` with the same
name overwrites them.

### Targeting and filter

What the cast acts on and which subjects qualify are resolved together, top-down, through three layers:

| Layer | Set by | Lives |
|---|---|---|
| **scopes** | an action, for its child actions (`Action.ToSource`, `Action.ToSubjectsInArea`, `Action.TargetsCollect`, `Action.TargetsFilter`, `Action.Multitarget*`, `EffectAction.Aura`, entity hit handlers) | until those child actions finish |
| **cast layer** | `Action.TargetsCollect` / `Action.TargetsFilter` with **Lifetime = Cast** | the rest of the cast — later actions, ticks, executor stages, OnFinished — until replaced or `Action.TargetingClean` |
| **original** | the cast's construction: what the caller passed to `UseAbility` plus the ability's filter, or the effect carrier (no filter) for an effect cast | the whole cast |

```csharp
IAbilityTargeting GetTargeting();          // top scope that sets one, else cast layer, else original
CTargetFilter     GetTargetFilter();       // top scope's, else cast layer's (when set), else original; null = match any
IAbilityTargeting GetOriginalTargeting();

// transient scopes - always dispose the handle
CastScope PushScope(IAbilityTargeting targeting);                       // retarget, filter stays
CastScope PushScope(IAbilityTargeting targeting, CTargetFilter filter); // retarget + replace filter
CastScope PushFilterScope(CTargetFilter filter);                        // replace filter only
int       ScopeDepth { get; }                                           // number of open scopes
void      UnwindTo(int depth);                                          // close every scope above depth

// cast layer
IAbilityTargeting GetCastTargeting();               // null = not set
void SetCastTargeting(IAbilityTargeting targeting); // also keeps the filter in effect now
void SetCastFilter(CTargetFilter filter);
void ClearCastLayer();                              // what Action.TargetingClean does

void ResetTargeting(IAbilityTargeting original = null, CTargetFilter filter = null); // drop every layer
```

Every scope carries a filter — its own, or the one in effect when it was pushed — and so does the cast
layer. Disposing a `CastScope` handle closes that scope and anything still open above it. A targeting is therefore always checked against the filter it was collected under, even after the
filter scope around it has closed.

Open a scope in a `using` and run the child actions through `CAbilityAction.RunActions`:

```csharp
using (cast.PushScope(new CAbilityTargeting_Subject(subject)))
    CAbilityAction.RunActions(_actions, cast);
```

`RunActions` closes every scope opened while its list runs, even when an action throws, so nothing pushed
inside a list can leak past it. Use it for every action list you run, nested or top-level.

See [Relations & Target Filters](Relations-And-Target-Filters#the-filter-stack) for how filters apply.

### Caster attributes

```csharp
void  SetCasterAttribute(AFID attr, float value);
float GetCasterAttribute(AFID attr, float def = 0f);
```

Behaviour depends on `ability_snapshot_attributes` in the core config:

- **on** — reads the snapshot taken at cast start; missing entries return `def`;
- **off** — reads live from the **root** source, so a proxied source (effect tick, aura) still reports the
  original caster's attributes rather than the effect bearer's.

### Duplication

| Method | Description |
|---|---|
| `CAbilityCast Fork(bool singleTarget = true)` | Independent copy for work that outlives the current action — a spawned entity, an applied effect. Variables and snapshot are copied, the source and globals container shared. The targeting layers are flattened: the current targeting and filter become the fork's original ones. A multitarget is reduced to its current target (`singleTarget`) or copied, so cycling it in the spawning cast never moves the fork's target. |
| `CAbilityCast Duplicate()` | Full copy, every targeting layer and open scope included. Targetings are shared (a multitarget's cursor too), filters cloned. Prefer `Fork` for anything that outlives the action. |
| `void UpdateWith(CAbilityCast other)` | Takes over the other cast's attribute snapshot and merges its variables into this one (the other's win). Targeting is left alone. Used by effect refresh with the `CastProps` flag. |

---

## `CAbilitySource`

A simple bridge between ability actions and whatever caused the ability. Sources form a **chain**, so a
proxied source can always trace back to the original caster — the **root**.

```
CAbilitySource_Caster (root)          ← the player casts a spell
  └─ CAbilitySource_Effect            ← the spell's DoT ticks on a target
       └─ CAbilitySource_Effect       ← that tick applies another effect
```

- `IsRootSource()` — is this the first source in the chain?
- `GetRootSource()` — the ultimate root (itself, if it is one). The chain is flattened at construction, so
  this is a field read, not a walk.

### Common API

| Member | Description |
|---|---|
| `Vector3 GetAbilityCreationPosition()` | Where projectiles and areas originate. |
| `Vector3 GetAbilityCreationDirection()` | Which way they are aimed. |
| `IAbilitySubject GetCasterEntity()` | The source's **current** entity — not necessarily the original caster. |
| `float GetAttributeValue(AFID)` | Attribute lookup through this source. |
| `bool BurnAbilityCost(uint abilityID)` | Pay an ability's costs. |
| `int GetAbilityCharges(uint abilityID)` | Current charges. |
| `bool AddAbilityCharges(...)` / `RemoveAbilityCharges(...)` | Charge control. |
| `bool CompareWith(CAbilitySource other)` | Identity test, per concrete type. |
| `static bool Compare(a, b, EApplyerSourceFilter)` | Applyer matching — see below. |

### The three built-in sources

| Type | Root? | `GetCasterEntity()` | Position / direction |
|---|---|---|---|
| `CAbilitySource_Caster` | yes | the caster host, if it is a subject | the host's ability creation point / direction |
| `CAbilitySource_Effect` | no — proxies its applyer | **the subject carrying the effect** | that subject's position / forward |
| `CAbilitySource_Environment` | yes | `null` | a fixed position / direction given at construction |

`CAbilitySource_Effect` is the one worth understanding: its *current* entity is the effect **bearer**, so
an aura's actions originate from the buffed unit, while the *root* is still the original caster, so
attributes, cost burning and "who applied this" all resolve to them.

`CAbilitySource_Environment` carries a string id and a fixed transform — use it for traps, hazard volumes
and world triggers that have no caster. `Examples/Shared/Scripts/environment/DEnvironmentEmitter.cs`
demonstrates it.

### Applyer source filter

`EApplyerSourceFilter` decides which existing effect instance an action, value or condition means:

| Value | Matches |
|---|---|
| `Any` | any applyer — no source constraint |
| `SameCurrent` | only the exact same current source |
| `SameRoot` | any proxy of the same caster (the usual choice) |

This is the **Applyer Source Filter** field on every effect-targeting node. `SameRoot` is the default and
is what you want when "my burn" must not refresh "their burn".

---

## `AFValue`

The variant type cast variables and custom-event params are stored in: bool, int, uint, long, ulong,
float, double, string, `Vector2`, `Vector3`. It is an immutable `readonly struct` with a numeric union —
zero boxing, zero heap allocation (beyond the string reference), safe in arrays and dictionaries.

`default(AFValue)` is `None`. Read it with `AsFloat()`, `AsInt()`, `AsString()` and friends.

---

## See also

- [Ability Caster](Ability-Caster)
- [Actions](Actions)
- [Values & Variables](Values-And-Variables)
- [Relations & Target Filters](Relations-And-Target-Filters)
