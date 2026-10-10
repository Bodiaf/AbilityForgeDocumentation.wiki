# Extending AbilityForge

Everything polymorphic in AbilityForge — actions, values, conditions, executors, timers, areas, costs,
cooldowns, effects, entity configs, spawners, collectors, sorters — is created from a **string type name**
in the library JSON. Register a class under a name and the loader can build it.

---

## The registration mechanism

```csharp
[CAbilityComponent("Knockback")]
public class CActionKnockback : CAbilityAction { ... }
```

`CAbilityFactory` builds its registry **once**, by reflection over every loaded assembly. Your class
registers itself — no manual factory edit, no `partial` switch to extend.

Details worth knowing:

- A concrete type is registered under every ancestor that is abstract **or** itself carries
  `[CAbilityComponent]`, plus under itself. So `Create<CAbilityAction>("Knockback")` and
  `Create<CActionKnockback>("Knockback")` both resolve.
- **Reusing a built-in type name overrides it** — last registration wins. Handy for replacing a built-in
  behaviour wholesale; dangerous by accident.
- `ScriptableObject`-derived types are created with `ScriptableObject.CreateInstance`, everything else with
  `Activator.CreateInstance`, so every extension point needs a parameterless constructor.
- `CAbilityFactory.InvalidateRegistry()` forces a rebuild.
- `CAbilityFactory.IsRegistered(baseType, "Name")` tells whether `Create` would resolve a name. The graph
  editor's **Validate** uses it to flag schema nodes with no class behind them.

Every extension needs the same three things:

1. a class with `[CAbilityComponent("Name")]`;
2. a `LoadJson(JObject)` override reading its fields;
3. a schema node whose `discriminator` is that same `"Name"` — see [Schema Reference](Schema-Reference).

Anything that can read a caster attribute must also override `CollectRequiredCasterAttributes`, or
attribute snapshotting will read `0` for it.

---

## A custom action

```csharp
using System.Collections.Generic;
using UnityEngine;
using Newtonsoft.Json.Linq;
using AbilityForge;

[CAbilityComponent("Knockback")]
public class CActionKnockback : CAbilityAction
{
    [SerializeField] private CAbilityVariable _force;
    [SerializeField] private bool _awayFromCaster = true;

    public override void LoadJson(JObject obj)
    {
        _force          = CAbilityVariable.Load(obj["force"], 0f);
        _awayFromCaster = obj["awayFromCaster"]?.Value<bool>() ?? true;
    }

    public override void CollectRequiredCasterAttributes(HashSet<AFID> outAttrs)
        => _force?.CollectRequiredCasterAttributes(outAttrs);

    public override bool ApplyAction(CAbilityCast cast)
    {
        IAbilitySubject target = cast.GetTargeting()?.GetTarget(cast);
        if (target.IsNull()) return false;

        Vector3 origin = cast.source?.GetAbilityCreationPosition() ?? Vector3.zero;
        Vector3 dir = (target.Position - origin).normalized;
        if (!_awayFromCaster) dir = -dir;

        var ev = new CAbilityActionEvent_Custom(cast.abilityID, cast.source, "knockback");
        ev.SetParams(new Dictionary<string, AFValue> {
            { "dirX",  dir.x }, { "dirZ", dir.z },
            { "force", _force.Get(cast) },
        });
        target.HandleAbilityEvent(ev);
        return true;
    }
}
```

Rules to respect:

- Resolve the target through `cast.GetTargeting().GetTarget(cast)` so the **current filter scope** is
  honoured. Do not add your own target-picking fields.
- Do not carry a condition — `Action.DoWithCondition` is the one node that does.
- Keep no mutable state on the action instance; it is shared across every clone of its owner. Put state on
  the cast.

Prefer sending an **event** to the subject over writing its state directly. `CAbilityActionEvent_Custom`
covers anything the built-in events do not.

### Value actions: `CActionApplyBase`

`Action.ApplyDamage`, `ApplyHealing`, `ResourceRestore` and `ResourceBurn` share one abstract base,
`CActionApplyBase`. It owns the `_value` variable, the **Modify Value By Stacks** flag
(`_modifyValueByStacks`, JSON `modifyValueByStacks`, default `true`) and the optional **Area**. It resolves
the target, sends the event to the target and to every subject in the area, and collects caster attributes
from `_value`. A subclass only creates its event and loads `_value` from its own JSON key:

```csharp
[CAbilityComponent("ApplyShield")]
public class CActionApplyShield : CActionApplyBase
{
    protected override CAbilityActionEvent_ApplyBase CreateEvent(CAbilityCast cast)
        => new CAbilityActionEvent_ApplyShield(cast.abilityID, cast.source);   // your event type

    public override void LoadJson(JObject obj)
    {
        base.LoadJson(obj);                            // loads "modifyValueByStacks" and "area"
        _value = CAbilityVariable.Load(obj["shield"]);
    }
}
```

| Hook | Default |
|---|---|
| `CreateEvent(cast)` | Abstract. Return a new event with your own fields set; `_value` is filled in afterwards. |
| `CalculateBaseValue(cast, target)` | `_value × GetValueStacksMultiplier(cast)`. The value sent to the primary target. |
| `CalculateAreaValue(cast, baseValue, baseTarget, areaTargets)` | `baseValue`. One value shared by every area target. `areaTargets` is a pooled list, so copy it if you keep it. |

`GetValueStacksMultiplier(cast)` returns `StacksCount` when `_modifyValueByStacks` is on and `1` when it is
off. An override of `CalculateBaseValue` should multiply by it, not by `StacksCount` directly, so the flag
keeps working.

A new event type has no `On*` handler. Handle it by overriding `HandleAbilityEvent` on your subject (see
[Actions › CAbilityActionEvent](Actions#cabilityactionevent)).

To change how a built-in computes its value, subclass it (`CActionApplyDamage`, `CActionApplyHealing`,
`CActionApplyResourceRestore`, `CActionApplyResourceBurn`) and override the hooks.
`Examples/DemoRPG/Scripts/DRPGActionApplyDamage.cs` adds damage amplifiers this way.

---

## A custom value

```csharp
[CAbilityComponent("ComboPoints")]
public class CAbilityValue_ComboPoints : CAbilityValue
{
    [SerializeField] private ESource _source = ESource.Caster;
    [SerializeField] private float _percent = 1f;

    public override void LoadJson(JObject obj)
    {
        _source  = CAbilityLoader.ParseEnum(obj.Value<string>("source"), ESource.Caster);
        _percent = obj["percent"]?.Value<float>() ?? 1f;
    }

    public override float Evaluate(CAbilityCast props)
    {
        IAbilitySubject subject = ResolveSourceSubject(props, _source);
        return subject is IComboHolder c ? c.ComboPoints * _percent : 0f;
    }
}
```

`ResolveSourceSubject(props, source)` is provided by the base and handles the caster-less case (`props ==
null`, as used by basic description rendering) — return a sensible fallback rather than throwing.

Implement `IAbilityValueParts` if the value has named sub-numbers a description should be able to print:

```csharp
public bool TryGetPart(string partName, CAbilityCast props, out float value)
{
    switch (partName)
    {
        case "max": value = _max; return true;
        default:    value = 0f;   return false;
    }
}
```

Keep part names lowercase and stable — descriptions reference them by name (`@{combo:max}`).

---

## A custom condition

```csharp
[CAbilityComponent("TargetIsMoving")]
public class CConditionTargetIsMoving : CCondition
{
    [SerializeField] private bool _mustBeMoving = true;

    public override void LoadJson(JObject obj)
        => _mustBeMoving = obj["mustBeMoving"]?.Value<bool>() ?? true;

    public override bool CheckCondition(CAbilityCast cast)
    {
        IAbilitySubject target = cast?.GetTargeting()?.GetTarget(cast);
        if (target.IsNull()) return false;
        return (target is IMovable m && m.IsMoving) == _mustBeMoving;
    }
}
```

Conditions must be **side-effect free** — they are evaluated at points where nothing should change.

---

## A custom area

```csharp
[CAbilityComponent("Torus")]
public class CActionAreaTorus : CActionArea
{
    public override void GetEntities(List<IAbilitySubject> result, CAbilityCast cast,
                                     IAbilityTargeting targeting = null,
                                     CTargetFilter filterOverride = null) { ... }

    public override bool GetRandomPointInside(CAbilityCast cast, IAbilityTargeting targeting,
                                              out Vector3 point) { ... }
}
```

Append to `result` rather than clearing it. Build on the shared helpers so the physics mask, subject
lookup, duplicate rejection and target filter are all honoured: `DrainSphere` / `DrainBox` run the
physics query and resolve colliders to subjects, and `TryAddMatching` rejects duplicates and applies the
filter. Rent the scratch list and duplicate set rather than allocating — a target filter can start a
nested area query, so each query needs its own:

```csharp
CTargetFilter filter = filterOverride ?? cast?.GetTargetFilter();
IAbilitySubject caster = cast?.source?.GetCasterEntity();
List<IAbilitySubject> hits = RentSubjectList();
HashSet<IAbilitySubject> seen = RentSeenSet(result);   // seeded with what result already holds
try
{
    DrainSphere(hits, center, outerRadius);            // may list a multi-collider subject more than once
    for (int i = 0; i < hits.Count; i++)
        if (IsInsideTorus(hits[i].Position))
            TryAddMatching(result, seen, hits[i], caster, filter);
}
finally { ReturnSeenSet(seen); ReturnSubjectList(hits); }
```

---

## A custom executor

```csharp
[CAbilityComponent("Charge")]
public class CAbilityExecutor_Charge : CAbilityExecutor
{
    [SerializeField] private CAbilityVariableBaked _maxTime;
    [SerializeField] private List<CAbilityAction> _onStartActions;

    public CAbilityExecutor_Charge() {}

    protected CAbilityExecutor_Charge(CAbilityExecutor_Charge src) : base(src)
    {
        _maxTime = src._maxTime.Clone();
        _onStartActions = src._onStartActions;   // shared by reference, on purpose
    }

    protected override CAbilityExecutor Clone() => new CAbilityExecutor_Charge(this);

    public override void Start(IAbilityExecutorHost host) { base.Start(host); FireActions(_onStartActions); }
    public override void Update() { /* ... */ if (done) Finished(true); }
}
```

`Clone()` is the important one. Every cast runs on a clone of the template, built by the copy
constructor. Chain it to `base(src)`, which copies the base fields (condition, *Can Continue*, post
executor, ...), and copy **only** your serialized template fields. Runtime fields (`_host`,
`_castProps`, timers' start times) are assigned in `Init`/`Start`. Action lists are copied **by
reference** — that is deliberate, since actions are stateless per call. Per-cast state such as
`CAbilityVariableBaked` or `CAbilityTimer` must be deep-copied with its own `Clone()`.

Subclassing a built-in executor works the same way. Override `Clone()` even when you add no fields;
otherwise the inherited one returns the parent type and your overrides never run:

```csharp
[CAbilityComponent("MyDischarge")]
public class MyDischarge : CAbilityExecutor_Discharge
{
    [SerializeField] private int _maxTicks;

    public MyDischarge() {}
    protected MyDischarge(MyDischarge src) : base(src) { _maxTicks = src._maxTicks; }
    protected override CAbilityExecutor Clone() => new MyDischarge(this);
}
```

`base.Start(host)` is the other one. It binds `_host` and notifies the caster through
`IAbilityExecutorHost.OnAbilityExecutorStarted`, which is what raises
`CAbilityCasterEvent_AbilityExecutorStarted`. An override that skips it raises no started event, and if
it also leaves `_host` unset, `Finished()` never reaches the caster and the cast hangs. If you need to
bind the host yourself instead of calling `base`, notify it explicitly:

```csharp
public override void Start(IAbilityExecutorHost host)
{
    _host = host;
    /* own state init */
    _host?.OnAbilityExecutorStarted(this);
}
```

Do not forget `CollectRequiredCasterAttributes`, calling `base` so the rest of the chain is walked.

---

## A custom effect action

```csharp
[CAbilityComponent("Reflect")]
public class CAbilityEffectAction_Reflect : CAbilityEffectAction
{
    public override void LoadJson(JObject obj) { ... }
    public override void OnApplied()  { /* hook up */ }
    public override void OnRemoved()  { /* unhook */ }
    public override void OnTick()     { /* per effect tick */ }
    public override void Update(long currentTime) { /* per frame */ }
}
```

Available hooks: `InitAction`, `OnApplied`, `OnRefreshed`, `OnTick`, `OnEffectStacksCountChanged`,
`OnExpire`, `OnRemoved`, `Update`. Read the effect's own cast props with
`_effect.GetStoredCastProps()`, and run action lists through `_effect.ApplyActions(list)`.

---

## A custom entity

See [Entities](Entities) — three pieces: the `IAbilityEntity` component on the prefab, a
`CAbilityEntityConfig` subclass for its data, and a schema node under `EntityConfig`.

---

## A custom timer, cost, cooldown, collector, sorter

Same shape in every case: derive from the base, tag it, override `LoadJson`, add a schema node.

| Base | Must implement |
|---|---|
| `CAbilityTimer` | `Clone()` (polymorphic copy), plus whatever `InitTimer` should derive |
| `CAbilityCost` | your fields; then handle it in your host's `CheckAbilityCost` / `BurnAbilityCost` |
| `CAbilityCooldown` | `Activate()`, `Update(long nowMS)` (the current absolute time — store end times, not time left), `GetTime()`, `GetTimeLeft()`, `LoadJson`; `Check()` and `IsIdle()` when your state is not a plain `_state` timer (see below) |
| `CAbilityTargetCollector` | `CollectTargets(cast)`, `CollectRequiredCasterAttributes` |
| `CAbilityTargetSorter` | only the `TryScore*` overloads for the element kinds you support — returning `false` means "unsupported", and the list is left untouched. The base sorts by score, stable and allocation-free |

**Cooldowns answer two separate questions.** `Check()` is "can the ability be used right now?";
`IsIdle()` is "is there nothing left to tick?". The base class answers both from `_state`, which is
correct only for a plain timer. If your cooldown holds anything else that has to keep ticking — charges
to refill, a lockout, a resource to regenerate — override `IsIdle()` to report `false` while that is
outstanding, or the caster stops updating your cooldown and raises `AbilityCooldownEnd` early.
`CAbilityCooldown_Charges` is the worked example.

---

## Replacing the subject layer

Deeper integration points, when the standard bases do not fit:

| Interface | Implement when |
|---|---|
| `IAbilitySubject` | Your entities need a different base class, or live outside the GameObject world. |
| `IAbilityCasterHost` | You want a caster on something that is not a `CAbilitySubjectCaster`. |
| `IAbilityRelationResolver` | **Always** — AbilityForge ships none. See [Relations](Relations-And-Target-Filters). |
| `IAbilityTextProvider` | You want localized names and descriptions. |
| `IAbilityEntity` | A prefab an ability spawns. |
| `IAbilityValueParts` | Your value type exposes named sub-numbers for descriptions. |
| `IAbilityGlobalsContainer` | You are building a custom globals source. |
| `IAbilityTargeting` / `IAbilityMultitargeting` | You need a targeting kind the built-ins do not cover — use base type `Custom`. Return `false` from `IsValid()` once the target is gone. |

You can also subclass `CAbility` or `CAbilityEffect` themselves (both are tagged polymorphic roots) when
an ability or effect needs data or behaviour of its own.

---

## Player builds (IL2CPP)

The library is built by reflection from type names in JSON, which the managed linker cannot see. With
*Managed Stripping Level* at Medium or High (common for mobile and WebGL) it would remove every class that
code never names — and the player would log `Unknown CAbilityAction type: …` for each library entry while
the editor works fine. AbilityForge guards against this:

- `Scripts/link.xml` keeps the whole `AbilityForge` assembly.
- Every base the factory creates through carries `[RequireDerived]`: `CAbility`, `CAbilityAction`,
  `CAbilityValue`, `CCondition`, `CAbilityExecutor`, `CAbilityTimer`, `CAbilityCost`, `CAbilityCooldown`,
  `CAbilityEffect`, `CAbilityEffectAction`, `CActionArea`, `CAbilityEntityConfig`, `CAbilityEntitySpawner`,
  `CAbilityTargetCollector`, `CAbilityTargetSorter`. Whenever a base is kept, all its subclasses in
  **any** assembly are kept with their constructors — your `[CAbilityComponent]` classes need nothing extra.
- `[CAbilityComponent]` carries `[RequireAttributeUsages]`, so the tag survives on every kept class.

What stays yours:

- **Bound enums.** A type named only in `enum_bindings` is invisible to the linker. Mark it `[Preserve]`
  (or list it in a `link.xml` of your own); an unresolvable binding is reported as an error at config load.
  ```csharp
  [UnityEngine.Scripting.Preserve]
  public enum EMyAttributes { Strength, Agility }
  ```
  The demo enums (`ExampleEnums.cs`, `D3PEnums.cs`, `DAEnums.cs`) do exactly this.
- **A polymorphic root of your own.** A new base you pass to `CAbilityFactory.Create<T>` yourself needs
  `[UnityEngine.Scripting.RequireDerived]` too — Demo3P's `D3PAbilityAnimationAction` is an example.
- **Your own reflection.** Anything else your code looks up by name follows Unity's usual
  *Managed code stripping* rules.

Before shipping, make one Medium/High-stripping player build and check the player log.

---

## Checklist for any extension

- [ ] `[CAbilityComponent("Name")]` on the class.
- [ ] Parameterless constructor.
- [ ] `LoadJson` reads every authored field, with sensible fallbacks.
- [ ] `CollectRequiredCasterAttributes` forwards to nested variables and action lists.
- [ ] `Clone()` copies serialized fields only, if the base needs one. Executors: copy constructor
      chained to `base(src)`, and `Clone()` overridden in every concrete subclass.
- [ ] No mutable per-cast state on the instance — put it on the `CAbilityCast`.
- [ ] Schema node with a matching `discriminator`, in a schema listed in the core config.
- [ ] Bound enums marked `[Preserve]` for IL2CPP — see [Player builds](#player-builds-il2cpp).

---

## Worked examples in the package

| File | Shows |
|---|---|
| `Examples/DemoRPG/Scripts/DRPGActionApplyDamage.cs` | Overriding a built-in action |
| `Examples/Shared/Scripts/vfx/DActionPlayMyVFX.cs` | A custom action driving presentation |
| `Examples/Shared/Scripts/abilities/DBasicProjectileConfig.cs` + `DBasicProjectileEntity.cs` | Entity config + entity pair |
| `Examples/Demo3P/Scripts/ability_system/D3PActionAnimation.cs` | A whole custom node family (animation actions) |
| `Examples/Demo3P/Scripts/ability_system/D3PDischargeWithCounter.cs` | A custom executor |
| `Examples/Shared/Scripts/DemoRelationsResolver.cs` | A relation resolver |

---

## See also

- [Schema Reference](Schema-Reference)
- [Actions](Actions)
- [Values & Variables](Values-And-Variables)
- [Entities](Entities)
