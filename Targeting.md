# Targeting

A targeting object answers "what does this cast act on". It is built **outside** AbilityForge — by your
input code, your AI, or a targeting action inside the cast — and handed to `UseAbility`.

Each targeting reports two things:

- a **base type** (`EAbilityTargetBaseType`) — `Subject`, `Position`, `Direction`, `Custom`, `None`;
- a **subtype** (`AFID`) — the finer id an ability declares in its **Targeting Type** field.

`CAbilityCaster.CanUseAbility` compares the **subtype** against the ability's. A mismatch returns
`MismatchTargetingType` before anything else happens, so build the right one:

```csharp
AFID needed = caster.GetAbilityTargetType(abilityID);
```

---

## `IAbilityTargeting`

| Member | Description |
|---|---|
| `EAbilityTargetBaseType GetTargetingType()` | Subject / Position / Direction / Custom / None. |
| `AFID GetTargetingSubtype()` | The subtype id matched against the ability. |
| `bool IsValid()` | Whether the targeting still points at something. `false` for a subject targeting whose subject is null or destroyed; always `true` for position and direction. |
| `IAbilitySubject GetTarget(CAbilityCast cast, CTargetFilter filterOverride = null)` | Resolves the target subject, **filtered**. Caster and active filter come from the cast; pass an override to test a different filter (conditions, aura queries). |
| `IAbilitySubject GetTarget(IAbilitySubject caster, CTargetFilter filter)` | Same, without a cast context — used by the pre-cast validation. |
| `Vector3 GetTargetPosition(CAbilitySource source)` | Where the target is. |
| `float GetDistanceToTarget(Vector3 from)` | Distance from a point. |
| `int CheckDistance(Vector3 from, float min, float max)` | Range check: `-1` too close, `0` in range, `1` too far. |

`GetTarget` returning `null` means "no legal target" — either there is none, or the current filter
rejected it. Position and direction targetings always return `null` from `GetTarget`: they have no
subject.

`IsValid` is unfiltered: it only asks whether the target still exists. It matters for anything that
reads a targeting over time — a projectile, a channel — because the subject can die mid-flight. A subject
targeting that lost its subject returns `Vector3.zero` from `GetTargetPosition`, so check `IsValid` first
and keep the last valid position. The example `DBasicProjectileEntity` does exactly that and keeps flying
to where the target was.

## `IAbilityMultitargeting`

Extra API for targetings that hold several targets at once. The list starts at the current "main"
target: index 0 is current, cycling moves it to the back.

| Member | Description |
|---|---|
| `int GetTargetsCount()` | Number of targets. Single-target types report 1. |
| `void CycleMultitarget()` | Advance the "main" target to the next in the list (the current one moves to the back). |
| `void ShuffleMultitarget()` | Randomly shuffle the list. |
| `void SortMultitarget(CAbilityTargetSorter sorter, Vector3 from)` | Sort the list in place. Leaves it unchanged if the sorter does not support the element type. |
| `IAbilityTargeting GetSingleTargeting()` | A single-target targeting for the current target. |
| `IAbilityTargeting GetTargetingAt(int index)` | A single-target targeting for the target `index` places after the current one, without moving the cursor. |
| `IAbilityMultitargeting CloneMultitarget()` | An independent copy: own list, same current target. |
| `bool HasValidTarget()` | True while any target is left. `IsValid()` looks at the current target only. |
| `bool MergeWith(IAbilityTargeting other, bool isUnique = true)` | Merge another targeting's targets into this list. |
| `bool MergeInto(IAbilityTargeting other, bool isUnique = true)` | Take the other's list as the base, merge this one's into it, adopt the result. |

Merging accepts a same-class multi (merging the list) or the matching single type (merging one entry);
anything else returns `false` and changes nothing.

A multitarget's cursor is shared state: whatever holds a reference sees it move when the list is cycled.
Hand anything that outlives the current action a `CAbilityCast.Fork()` (or `GetSingleTargeting()`) rather
than the multitarget itself.

---

## Built-in targetings

| Class | Base type | Subtype | Constructed with |
|---|---|---|---|
| `CAbilityTargeting_Subject` | `Subject` | `Subject` (or `Self`) | one `IAbilitySubject` |
| `CAbilityTargeting_MultiSubject` | `Subject` | `MultiSubject` | `List<IAbilitySubject>` |
| `CAbilityTargeting_Position` | `Position` | `Position` | one `Vector3` |
| `CAbilityTargeting_MultiPosition` | `Position` | `MultiPosition` | `List<Vector3>` |
| `CAbilityTargeting_DirectionCaster` | `Direction` | `DirectionCaster` | a direction, plus a "fixed" flag |
| `CAbilityTargeting_DirectionFixed` | `Direction` | `DirectionFixed` | a world start point and direction |
| `CAbilityTargeting_MultiDirectionCaster` | `Direction` | `MultiDirectionCaster` | `List<Vector3>` of directions |
| `CAbilityTargeting_MultiDirectionFixed` | `Direction` | `MultiDirectionFixed` | `List<SEntry>` of start+direction pairs |

Notes:

- **Self.** Pass the `Self` subtype explicitly for self-cast abilities:
  `new CAbilityTargeting_Subject(me, AFGlobals.selfSubtypeAFID)`.
- **DirectionCaster** with `fixedDirection = false` treats its vector as **caster-local**: it is rotated
  by the caster's aim each time it is read, so a fan of bolts follows the caster. With `true`, the vector
  is used as a world direction.
- **Direction targetings** have no distance: `GetDistanceToTarget` returns `0` and `CheckDistance` always
  passes. Range gating a direction ability has to happen in the area shape instead.
- **Validity.** Subject targetings are valid while their subject is alive; a multi-subject checks only its
  **current** target. Position and direction targetings are always valid.
- Subject references are **runtime-only** and never serialized — `[SerializeReference]` cannot carry a
  `UnityEngine.Object`, so it would silently drop a MonoBehaviour subject.

Building one:

```csharp
// single subject
caster.UseAbility(id, new CAbilityTargeting_Subject(enemy));

// ground-targeted
caster.UseAbility(id, new CAbilityTargeting_Position(hit.point));

// cone in front of the caster
caster.UseAbility(id, new CAbilityTargeting_DirectionCaster());

// three-bolt spread, caster-relative
var dirs = new List<Vector3> {
    Quaternion.Euler(0, -15, 0) * Vector3.forward,
    Vector3.forward,
    Quaternion.Euler(0,  15, 0) * Vector3.forward,
};
caster.UseAbility(id, new CAbilityTargeting_MultiDirectionCaster(dirs));
```

---

## Retargeting inside a cast

Targetings are also created **during** a cast. A node retargets its child actions with a scope that
closes when they finish (see [Cast Context](Cast-Context-And-Sources#targeting-and-filter)):

| Node | Child actions run on |
|---|---|
| `Action.ToSubjectsInArea` | each subject found in an area, one at a time |
| `Action.TargetsCollect` | a whole new targeting built by a **collector** |
| `Action.ToSource` | the source's own subject (or the root source's), under a self-only filter |
| `Action.MultitargetApplyForEach` | each target of the current list alone, one iteration per target; the list is not cycled. Sets `&{MultitargetCount}` and `&{MultitargetIndex}` |
| `Action.MultitargetApplyAndCycle` | the current target alone, then the list advances for the actions that follow. Sets `&{MultitargetCount}` |
| `EffectAction.Aura` | each tracked subject, per action invocation |

### Temporary and permanent targeting

A scope is **temporary**: it lasts for the node's child actions. To keep targets for a later part of the
cast — the next executor stage, every tick of a channel, OnFinished — collect them with
**Lifetime = Cast**. They become the cast layer: everything that runs afterwards uses them until another
Cast-lifetime collect replaces them or `Action.TargetingClean` drops them. The filter in effect at
collection time is kept with them.

```
Timer.onFinished:  TargetsCollect (RngPositions, Lifetime = Cast)     // pick 20 points once
Discharge.onTick:  MultitargetApplyAndCycle { SpawnEntity }           // one point per tick
```

A Cast-lifetime collect inside a repeated list (a tick, a loop) replaces the previous result rather than
adding to it, and its area query starts from whatever targeting is current — the previous result
included. Put an `Action.TargetingClean` first when every run should start from the original target.

---

## Target collectors

`CAbilityTargetCollector` builds a new targeting mid-cast. `Action.TargetsCollect` runs one and runs its
child actions on the result. All collectors share **Include Initial Target** (on by default), which seeds the
result with the incoming target. **AreaSubject** also honours it when off: the incoming target is removed
even when it stands inside the area.

### `TargetCollector.AreaSubject`

Runs its own area query and repackages the entities found:

| Field | Meaning |
|---|---|
| **Area** | The area query. Returns no targeting when unset. |
| **Targeting Type** | What to produce: `Subject` → multi-subject; `Position` → multi-position built from each entity's position; `DirectionFixed` → multi-direction where every entry keeps the query origin; `DirectionCaster` → the same directions without stored origins (as world directions — `fixedDirection = true`). Directions are `target − inputTargetPosition`, normalised. |
| **Sorter** | Orders the collected subjects **before** the cap. `null` = area order. |
| **Max Targets** | Keeps the first N after sorting. `-1` = unlimited. |

### `TargetCollector.RngPositions`

Ignores the entities in the area and samples random **points** inside its shape (XZ plane):

| Field | Meaning |
|---|---|
| **Area** | The shape sampled. |
| **Count** | Total points in the output, including the initial target position when included. Clamped to `max_action_iterations`. A slot whose sample fails (no valid point in the shape) is skipped, so the output can be shorter. |
| **Allow Repeats** | When off, re-samples up to 16 times per slot to avoid duplicates. |
| **Sorter** | Orders the sampled points. |

Meteor showers, scattered ground effects.

### `TargetCollector.ChainSubject`

Builds a chain by hopping a circle from link to link:

| Field | Meaning |
|---|---|
| **Radius** | Radius of the circle re-centred on each link. |
| **Chain Count** | Max hops. Total = chain count + 1 when the initial target is included. |
| **Sorter** | Orders the in-range candidates each hop; the first non-chained one becomes the next link. |

Stops early when no new candidate is found. Chain lightning.

---

## Target sorters

`CAbilityTargetSorter` reorders a multi-target list in place. A sorter only implements the element kinds
it supports; unsupported lists are **left unchanged** rather than erroring.

| Node | Score | Supports |
|---|---|---|
| `TargetSorter.Distance` | distance from the reference point | subjects, positions, fixed-direction entries. **Not** raw direction vectors. |
| `TargetSorter.Health` | current HP, or current/max when **By Percent** | subjects only |
| `TargetSorter.Random` | none — shuffles the list | every element kind |

All except `Random` expose **Ascending** (lowest score first). The sort is **stable**: items with equal
scores keep their current order. It allocates nothing once its scratch buffers have grown, so sorting large
area results every tick is cheap.

A custom sorter overrides only the `TryScore*` methods for the element kinds it supports (`TryScoreSubject`,
`TryScorePosition`, `TryScoreDirection`, `TryScoreDirEntry`); the base class does the sorting. Returning
`false` for any element leaves the whole list untouched. Override the `Sort*` methods instead only when the
order is not score-based — `Random` does that to shuffle.

`Action.TargetsSort` applies one to the current targeting, using
`source.GetAbilityCreationPosition()` as the reference point.

---

## See also

- [Relations & Target Filters](Relations-And-Target-Filters)
- [Cast Context & Sources](Cast-Context-And-Sources)
- [Actions](Actions)
- [Node Reference](Node-Reference) — `TargetCollector.*`, `TargetSorter.*`, `ActionArea.*`
