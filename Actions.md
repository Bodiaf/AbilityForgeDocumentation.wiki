# Actions

`CAbilityAction` is the base class of all of the world's (✨)magic(✨). An action is the main unit of work
inside an ability: it deals damage, applies an effect, spawns a projectile, branches, retargets. If you
want the system to do something it does not do yet, **this is your starting point** — inherit and do
things.

---

## The contract

```csharp
public abstract class CAbilityAction : ScriptableObject
{
    public abstract bool ApplyAction(CAbilityCast castProperties);
    public virtual void CollectRequiredCasterAttributes(HashSet<AFID> outAttrs) { }
    public virtual void LoadJson(JObject obj) { }
}
```

| Member | Description |
|---|---|
| `ApplyAction(cast)` | Do the work. Return value reports success; most callers ignore it. |
| `CollectRequiredCasterAttributes(outAttrs)` | Declare every caster attribute this action can read, so attribute snapshotting knows what to freeze. Nested action lists must be walked too — use `CAbilityAction.CollectFromActionList`. |
| `LoadJson(obj)` | Read your fields from the library JSON. |

Rules that hold for every action:

- **Targets are not the action's business.** An action resolves its target from
  `cast.GetTargeting().GetTarget(cast)`, which applies the cast's **current filter**. Retargeting
  and filtering are separate nodes.
- **Run child action lists through `CAbilityAction.RunActions`**, inside a `using (cast.PushScope(...))`
  when you retarget them. See [Cast Context](Cast-Context-And-Sources#targeting-and-filter).
- **Actions carry no condition.** Only `Action.DoWithCondition` has one — wrap anything you want gated in
  its **On True** list.
- **Actions are stateless per call.** The same instance is shared by every clone of its owning template;
  keep all mutable state on the `CAbilityCast`.

---

## Where action lists live

| Owner | Lists |
|---|---|
| Ability | **On Activated**, **On Finished** |
| `Executor.Instant` | **Actions** |
| `Executor.Timer` | **On Start**, **On Finished** |
| `Executor.Discharge` | **On Discharge Start**, **On Discharge Tick**, **On Discharge Finished** |
| `Executor.Manual` | **On Start**, **On Continue**, **On Break** |
| Effect | **On Apply**, **On Expire**, **On Remove** |
| `EffectAction.Periodic` | **On Tick** |
| `EffectAction.Aura` | **On Enter**, **On Exit**, **On Tick** |
| Flow / targeting actions | their own nested lists |

> **(!)** These lists are **shared by reference** between the authored template and every runtime clone.
> Mutating one at runtime changes the ability for every caster.

---

## Built-in actions by group

Full parameter tables in the [Node Reference](Node-Reference).

### Apply

| Node | What it does |
|---|---|
| `Action.ApplyDamage` | Sends damage to the target. Optional **Area** splashes it to everyone around each primary target. |
| `Action.ApplyHealing` | Same, healing. |
| `Action.ToSubjectsInArea` | Runs its child actions once per subject found in an area. |
| `Action.ToSource` | Runs its child actions retargeted at the source's subject — or the **root** source's, i.e. the original caster. |

### Resource

| Node | What it does |
|---|---|
| `Action.ResourceRestore` | Restores a named resource on the target. Optional **Area** splashes the restore around each target. |
| `Action.ResourceBurn` | Drains a named resource from the target. Optional **Area** splashes the drain. Not the ability's own cost — that is `AbilityBurnCost`. |

### Ability

| Node | What it does |
|---|---|
| `Action.AbilityBurnCost` | Pays the currently-casting ability's cost list through the source. For abilities with **Burn Cost On Activation** off — with it on, the caster already paid on commit. |
| `Action.AbilityAddCharges` | Gives charges back to a `Charges` cooldown — this ability or another by id. Capped at **Max Charges**. |
| `Action.AbilityRemoveCharges` | Takes charges from a `Charges` cooldown — this ability or another by id. Stops at zero. |

### Effect

| Node | What it does |
|---|---|
| `Action.EffectApply` | Applies a library effect, with an on-exists policy (`DoNothing` / `Replace` / `Refresh`). |
| `Action.EffectRefresh` | Refreshes an existing instance per its refresh flags. |
| `Action.EffectAddStack` | Adds stacks to an existing instance, capped at the effect's maximum. Does **not** refresh the duration. |
| `Action.EffectRemoveStack` | Removes stacks from an existing instance (negative = all). The effect ends when none are left. |
| `Action.EffectAddDuration` | Prolongs (or shortens) an instance — within the effect's duration budget, unless the action sets `overMaximum`, see [Effects](Effects#duration). |
| `Action.EffectRemoveByID` | Removes instances of one effect. |
| `Action.EffectRemoveByClass` | Removes instances of a class + variant, picked at random — dispels and purges. |

Every one of these takes an **Applyer Source Filter**: whose instance do you mean? See
[Cast Context & Sources](Cast-Context-And-Sources#applyer-source-filter).

### Targeting

| Node | What it does |
|---|---|
| `Action.TargetsFilter` | Runs children under another filter; **Lifetime = Cast** keeps it for the rest of the cast. |
| `Action.TargetsCollect` | Runs a collector and runs children on the result; **Lifetime = Cast** keeps it for the rest of the cast. |
| `Action.TargetsSort` | Sorts the current multi-target list in place. |
| `Action.MultitargetApplyForEach` | Runs children once per target in the list, each on that target alone. Children read `&{MultitargetCount}` and `&{MultitargetIndex}`. |
| `Action.MultitargetApplyAndCycle` | Runs children once on the current target alone, then advances the main target. Children read `&{MultitargetCount}`. |
| `Action.TargetingClean` | Drops the Cast-lifetime targets and filter, back to the original target. |

### Cast variables

| Node | What it does |
|---|---|
| `Action.CastVarSet` | Sets `&{name}` on the cast. |
| `Action.CastVarModify` | Adds to it (`Increase` / `Decrease`), optionally creating it. |
| `Action.CastVarDelete` | Removes it. |

### Subject

| Node | What it does |
|---|---|
| `Action.SubjectFlagAdd` | Sets a flag on the target — a free marker your game reads, tested by `Condition.TargetHasFlag`. |
| `Action.SubjectFlagRemove` | Clears a flag from the target. |
| `Action.SubjectCustomEvent` | Sends a named event with a parameter map to the target's `HandleAbilityEvent`. **Your escape hatch** for anything the built-ins do not cover. |

### Flow

| Node | What it does |
|---|---|
| `Action.DoWithCondition` | Branches on a condition. The only action that carries one. |
| `Action.DoWithChance` | Rolls against a chance; chances above 1 buy extra rolls. |
| `Action.DoXTimes` | Repeats its list N times. |

### Entity

| Node | What it does |
|---|---|
| `Action.SpawnEntity` | Instantiates a prefab through a spawner and hands it a config + the cast. |

---

## `CAbilityActionEvent`

Actions do not write your entity's state. They send an **event** to
`IAbilitySubject.HandleAbilityEvent(ev)`, and the subject decides what happens.

Every event carries the ability id and the source that raised it:

```csharp
public abstract class CAbilityActionEvent
{
    public uint actionAbilityID;
    public CAbilitySource actionAbilitySource;
}
```

| Event | Payload | Handler on `CAbilitySubject` |
|---|---|---|
| `_ApplyDamage` | `value`, `damageType` | `OnApplyDamageEvent` |
| `_ApplyHealing` | `value` | `OnApplyHealingEvent` |
| `_RestoreResource` | `resource`, `value` | `OnRestoreResourceEvent` |
| `_BurnResource` | `resource`, `value` | `OnBurnResourceEvent` |
| `_ApplyEffect` | `effect`, `replaceExisting` | `OnApplyEffectEvent` |
| `_RefreshEffect` | `effectID`, `castProps`, `refreshFlags`, `additionalStacks`, applyer filter | `OnRefreshEffectEvent` |
| `_AddEffectStack` / `_RemoveEffectStack` | `effectID`, `count`, applyer filter | `OnAddEffectStackEvent` / `OnRemoveEffectStackEvent` |
| `_AddEffectDuration` | `effectID`, `duration`, applyer filter, `overMaximum` | `OnAddEffectDurationEvent` |
| `_RemoveEffectID` | `effectID`, `count`, applyer filter | `OnRemoveEffectsByIDEvent` |
| `_RemoveEffectClass` | `effectClass`, `effectVariant`, `count`, applyer filter | `OnRemoveEffectsByClassEvent` |
| `_Custom` | `EventName`, `Params` (`Dictionary<string, AFValue>`) | *(none — handle it yourself)* |

The four value events (damage, healing, resource restore and burn) derive from
`CAbilityActionEvent_ApplyBase`, which holds `value`.

The effect events are fully implemented by `CAbilitySubject`. The damage / healing / resource ones are
**empty by default** — that is the seam where the ability system meets your game's stats.

`_ApplyEffect` carries a live effect instance that was created before the event was sent. If the subject
does **not** apply it — an override that filters on immunity, resistance or a cap — call `ev.Reject()`
to destroy the pending instance and prevent a memory leak. See
[Ability-Subjects.md](Ability-Subjects#refusing-an-effect--call-reject).

Custom events have no default handler at all. Intercept them by overriding `HandleAbilityEvent`:

```csharp
public override void HandleAbilityEvent(CAbilityActionEvent ev)
{
    if (ev is CAbilityActionEvent_Custom c && c.EventName == "knockback")
    {
        float force = c.Params.TryGetValue("force", out AFValue v) ? v.AsFloat() : 0f;
        _rb.AddForce(transform.forward * -force, ForceMode.Impulse);
        return;
    }
    base.HandleAbilityEvent(ev);
}
```

---

## Areas

`CActionArea` is the spatial query shared by damage/heal splash, `Action.ToSubjectsInArea`, collectors and
auras. It uses the core config's **Physics Mask** and **Area Query Triggers** (trigger colliders are
ignored by default). A subject with several colliders is returned once, and results are filtered by the
cast's current target filter. There is no global target cap — use **Max Targets** on `ActionArea.Ray` or
`TargetCollector.AreaSubject`. For layer setup and
how hit colliders are mapped to subjects, see
[Core & Config › Area queries](Core-And-Config#area-queries-layers-and-subject-lookup).

| Node | Shape | Parameters |
|---|---|---|
| `ActionArea.Circle` | sphere overlap around the target position | **Radius** |
| `ActionArea.Cone` | cone on the XZ plane around the forward vector | **Angle**, **Radius**, local **Offset X/Y/Z** |
| `ActionArea.Line` | box along the forward vector | **Length**, **Width**, local **Offset X/Y/Z** |
| `ActionArea.Ray` | raycast along the forward vector | **Length**, **Max Targets**, local **Offset X/Y/Z** |

Offsets are applied in the resolved local frame: X = right, Y = world up, Z = forward.

---

## Writing your own

See [Extending AbilityForge](Extending-AbilityForge) for the full walkthrough. In short:

```csharp
[CAbilityComponent("MyAction")]
public class CActionMyThing : CAbilityAction
{
    [SerializeField] private CAbilityVariable _power;

    public override void LoadJson(JObject obj)
    {
        _power = CAbilityVariable.Load(obj["power"], 0f);
    }

    public override void CollectRequiredCasterAttributes(HashSet<AFID> outAttrs)
        => _power?.CollectRequiredCasterAttributes(outAttrs);

    public override bool ApplyAction(CAbilityCast cast)
    {
        IAbilitySubject target = cast.GetTargeting()?.GetTarget(cast);
        if (target.IsNull()) return false;

        target.HandleAbilityEvent(
            new CAbilityActionEvent_ApplyDamage(cast.abilityID, cast.source, _power.Get(cast)));
        return true;
    }
}
```

Then add a matching node to your `.afschema` so it appears in the graph.

For a damage / healing / resource-style action, derive from `CActionApplyBase` instead: it already handles
the target, the optional **Area** and stacks. See
[Extending AbilityForge › Value actions](Extending-AbilityForge#value-actions-cactionapplybase).

---

## See also

- [Ability Subjects](Ability-Subjects) — the receiving end
- [Cast Context & Sources](Cast-Context-And-Sources)
- [Values & Variables](Values-And-Variables)
- [Node Reference](Node-Reference)
