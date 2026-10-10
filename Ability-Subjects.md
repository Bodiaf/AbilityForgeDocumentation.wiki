# Ability Subjects

A **subject** is anything abilities can target: characters, dummies, props, breakable crates, hazard
volumes. Every object that should interact with abilities — as a caster, as a target, or both — must be a
subject, or have a live bridge component that is one.

Three levels of integration, pick one per class:

| Level | Type | Use when |
|---|---|---|
| 1 | `IAbilitySubject` | Your entity already has a base class, or lives outside the GameObject world. You implement everything. |
| 2 | `CAbilitySubject` (abstract `MonoBehaviour`) | The usual case. Effects, flags, categories and modifiers are handled for you; you override the hooks that touch your own stats. |
| 3 | `CAbilitySubjectCaster` (abstract, extends `CAbilitySubject`) | The entity also **casts**. Adds a wired-up `CAbilityCaster` and host callbacks. |

---

## `IAbilitySubject`

The contract. Implementations are **not required to be MonoBehaviours**.

> **(!) Never null-check a subject with plain `==`.** An `IAbilitySubject` reference is an interface
> reference, so `== null` compares references and reports a *destroyed* MonoBehaviour as still present.
> Use the `IsNull()` extension, which honours Unity's destroyed-object semantics:
> ```csharp
> if (target.IsNull()) return;   // AbilitySubjectExtensions.IsNull
> ```

### World placement

| Member | Meaning |
|---|---|
| `Vector3 Position { get; }` | Where the subject is. Component-backed subjects forward `transform.position`. |
| `Vector3 Direction { get; }` | Which way it faces. Component-backed subjects forward `transform.forward`. |

Used by area queries, range checks, spawn anchors and direction targeting.

### Categories

| Member | Meaning |
|---|---|
| `IReadOnlyList<AFID> CategoryTags()` | The subject's absolute, intrinsic tags (`player`, `prop`, ...). |
| `bool IsMatchingCategory(List<AFID> tags, ETagMatch mode = Any)` | Match those tags against a list. Empty/null `tags` passes. |

Relations (`ally`/`enemy`/...) are **not** stored here — they are computed per caster by your
[relation resolver](Relations-And-Target-Filters).

### Flags

| Member | Meaning |
|---|---|
| `void AddEntityFlag(AFID flag)` | Set a boolean marker on the subject (`stunned`, `rooted`, `burning`, ...). |
| `void RemoveEntityFlag(AFID flag)` | Clear it. |
| `bool HasEntityFlag(AFID flag)` | Test it. |

Flags are pure markers — AbilityForge never acts on them by itself. They are set by
`Action.SubjectFlagAdd` / `SubjectFlagRemove` and read by `Condition.TargetHasFlag`; what a flag *does*
is your game's business.

### Ability events

| Member | Meaning |
|---|---|
| `void HandleAbilityEvent(CAbilityActionEvent ev)` | **The single entry point for everything an ability does to this subject.** |

Damage, healing, resource changes and every effect operation arrive here as a `CAbilityActionEvent`. See
[Actions](Actions) for the event list.

### Effects

| Member | Meaning |
|---|---|
| `bool HasEffect(uint id, CAbilitySource source = null, EApplyerSourceFilter = Any)` | Is a matching effect instance present? |
| `CAbilityEffect GetEffect(uint id, ...)` | The matching instance, or `null`. |
| `int GetEffectStacks(uint effectID, ...)` | Stack count of the matching instance, `0` if absent. |
| `bool RemoveEffect(CAbilityEffect effect)` | Remove a specific instance. |
| `bool RemoveEffect(uint id, ...)` | Remove the first matching instance. |

The `source` + `EApplyerSourceFilter` pair selects **whose** instance you mean — see
[Cast Context & Sources](Cast-Context-And-Sources#applyer-source-filter).

### Stats

| Member | Meaning |
|---|---|
| `float GetCurrentHP()` / `float GetMaxHP()` | Health, for HP values, sorters and HP conditions. |
| `float GetResource(AFID)` / `float GetMaxResource(AFID)` | A named resource (mana, energy, ...). |
| `float GetAttributeValue(AFID attributeID)` | A named attribute, **with your modifiers already applied**. |

AbilityForge only reads these. It never writes HP or resources directly — it sends an event and lets you
decide what happens.

### Attribute modifiers

| Member | Meaning |
|---|---|
| `bool AddAttributeModifier(CAttributeModifier)` | A buff/debuff term arrived; start counting it. |
| `bool UpdateAttributeModifier(CAttributeModifier)` | Its baked value changed (stacks, refresh); recompute. |
| `bool RemoveAttributeModifier(CAttributeModifier)` | It ended; stop counting it. |

Each modifier carries a stable `Uid`, an attribute `Type` and a baked `Value`. **How** modifiers combine
(additive, multiplicative, capped) is your formula — AbilityForge just tells you which terms are active.

---

## `CAbilitySubject`

`abstract class CAbilitySubject : MonoBehaviour, IAbilitySubject`

The middle integration level. It already implements:

- `Position` / `Direction` from the transform;
- the category list and `IsMatchingCategory`;
- the flag set;
- the **active effects list**, with per-frame update, expiry, stack handling and safe mid-loop removal;
- the **attribute modifier map**, keyed by modifier uid;
- `HandleAbilityEvent`, which dispatches each event to a matching `On*` handler.

### What you must override

These return `0f` in the base class. Override them once your entity actually has HP, resources and
attributes — HP values, resource values, sorters and conditions all read through them.

```csharp
public virtual float GetCurrentHP();
public virtual float GetMaxHP();
public virtual float GetResource(AFID resource);
public virtual float GetMaxResource(AFID resource);
public virtual float GetAttributeValue(AFID attributeID);
```

### What you should override

Empty in the base class — this is where an ability's work becomes your game's state change:

| Hook | When it fires |
|---|---|
| `OnApplyDamageEvent(ev)` | An `Action.ApplyDamage` landed. `ev` is `CAbilityActionEvent_ApplyDamage` (`value`, `damageType`). |
| `OnApplyHealingEvent(ev)` | An `Action.ApplyHealing` landed. |
| `OnRestoreResourceEvent(ev)` | `Action.ResourceRestore`. |
| `OnBurnResourceEvent(ev)` | `Action.ResourceBurn`. |
| `OnEffectApplied(effect)` | An effect was added to this subject. For constant effects: apply the change. Raised after the effect's **On Apply** actions; not raised when those actions already removed the effect (you get only `OnEffectRemoved` then). |
| `OnEffectUpdated(effect)` | An effect was refreshed. For constant effects: update the change. |
| `OnEffectRemoved(effect)` | An effect left. For constant effects: revert the change. |
| `OnModifierAdded/Updated/Removed(uid)` | An attribute modifier entered, changed or left. Recompute your cached attribute totals here. |

### What you can override

Already implemented, override only to change the policy:

| Hook | Base behaviour |
|---|---|
| `HandleAbilityEvent(ev)` | Switches on the event type and calls the matching `On*` handler. Override to intercept, log, or add your own event kinds. |
| `Awake()` / `Update()` | `Update()` ticks the effect list. **Call `base.Update()`** if you override it. |
| `OnDestroy()` | Calls `RemoveAllEffects` — through the normal removal path, or silently while the scene is tearing down (`AbilityLifecycle.IsTearingDown`). Without it an aura's exit actions never fire, constant effects never revert and the instances leak. **Call `base.OnDestroy()`** if you override it. |
| `RemoveAllEffects(bool fireRemoveActions = true)` | Drops every active effect. `true`: each goes through `RemoveEffect` (On Remove actions, aura exits, modifier reverts, `OnEffectRemoved`). `false`: the instances are only destroyed. |
| `AddEntityFlag` / `RemoveEntityFlag` / `HasEntityFlag` | Plain `HashSet<AFID>`. |
| `OnApplyEffectEvent` | Adds the effect, honours the replace policy, subscribes to expiry. If your override refuses the effect, call `ev.Reject()` — see below. |
| `OnRefreshEffectEvent` | Refreshes the matching instance per its flags. |
| `OnAddEffectStackEvent` / `OnRemoveEffectStackEvent` | Adds/removes stacks; full-removes at zero. |
| `OnAddEffectDurationEvent` | Prolongs or shortens the matching instance, within its duration budget unless the event sets `overMaximum`. |
| `OnRemoveEffectsByIDEvent` / `OnRemoveEffectsByClassEvent` | Bulk removal; by-class matches class **and** variant and picks matches at random. |

### Effect bookkeeping details

- Removal **tombstones** the slot (sets it to `null`) instead of shifting the list, so indices stay stable
  while iterating; the list is compacted at the end of the frame.
- The per-frame count is frozen, so effects added mid-loop (by an aura, say) are skipped until the next
  frame.
- Removing an effect calls `effect.OnRemoved()` and then destroys the instance.

### Refusing an effect — call `Reject()`

The effect instance is created and initialized **before** the subject sees the event, and only the
subject's effect list owns it afterwards. So if you do not apply the effect — immunity, resistance, a
cap on the number of debuffs — you must call `ev.Reject()` to clean up the pending instance and prevent
a memory leak. Returning early without it orphans one `CAbilityEffect` (and its copied action graph) per
application; an area DoT hitting an immune target leaks one per tick.

```csharp
public override void OnApplyEffectEvent(CAbilityActionEvent ev)
{
    var e = ev as CAbilityActionEvent_ApplyEffect;
    if (e != null && IsImmuneTo(e.effect))
    {
        e.Reject();  // destroys the pending instance
        return;
    }
    base.OnApplyEffectEvent(ev);
}
```

`Reject()` is safe to call more than once and clears `effect`. Do **not** call it after the effect was
applied — the subject owns it then, and `RemoveEffect` is the way out.

### Minimal subclass

```csharp
public class MyCharacter : CAbilitySubject
{
    [SerializeField] float _hp = 100f, _hpMax = 100f;

    protected override void Awake()
    {
        base.Awake();
        _categoryTags.Add(new AFID(EMyCategory.Character));
    }

    public override float GetCurrentHP() => _hp;
    public override float GetMaxHP()     => _hpMax;

    public override void OnApplyDamageEvent(CAbilityActionEvent ev)
    {
        if (ev is CAbilityActionEvent_ApplyDamage e)
            _hp = Mathf.Max(0f, _hp - e.value);
    }
}
```

---

## `CAbilitySubjectCaster`

`abstract class CAbilitySubjectCaster : CAbilitySubject, IAbilityCasterHost`

Everything `CAbilitySubject` has, plus a `CAbilityCaster` that is created, initialised in `Awake()`,
ticked in `Update()` and shut down in `OnDestroy()` (before the effects are removed) for you.

```csharp
protected CAbilityCaster _abilityCaster = new CAbilityCaster();
public    CAbilityCaster AbilityCaster => _abilityCaster;
```

### Protected helpers (thin forwards to the caster)

| Method | Forwards to |
|---|---|
| `IsAbilityAvailable(uint abilityID)` | `caster.IsAbilityAvailable` |
| `GetAbilityTargetType(uint abilityID)` | `caster.GetAbilityTargetType` |
| `UseAbility(uint abilityID, IAbilityTargeting targeting)` | `caster.UseAbility` |
| `BreakAbilityUse()` | `caster.BreakAbilityUse` |
| `GetGCD()` | `caster.GetGCD` |
| `GetAbilityCooldown(uint abilityID)` | `caster.GetAbilityCooldownTime` |
| `IsCasting()` | `caster.IsCasting` |
| `GetKnownAbility(uint abilityID)` | `caster.GetKnownAbility` |

### `IAbilityCasterHost` implementation

The caster asks the host for everything it does not own itself.

| Member | Base behaviour | `virtual`? | Override when |
|---|---|---|---|
| `GetHostResource(caster, resource)` | forwards to `GetResource` | yes | your caster reads a different pool than the subject |
| `GetHostAttribute(caster, attributeID)` | forwards to `GetAttributeValue` | yes | same |
| `CheckAbilityCost(caster, ability)` | walks the ability's cost list and compares each `Resource` cost against `GetResource` | yes | you have non-resource costs (items, charges, health) |
| `BurnAbilityCost(caster, ability)` | `true` (does nothing) | yes | **always, if you have costs** — this is where you actually spend them |
| `OnAbilityEvent(caster, evt)` | empty | yes | you want caster events for UI, animation or audio |
| `GetHostPosition(caster)` | `transform.position` | yes | range checks should measure from somewhere else |
| `GetHostAbilityCreationPoint(caster)` | `transform.position` | yes | you need a muzzle, hand or staff tip |
| `GetHostAbilityCreationDirection(caster)` | `transform.forward` | yes | you need camera aim rather than body facing |
| `CanStartCharging(caster)` | `true` | yes | you want to gate casting (stunned, silenced, mid-animation) |

> **(!)** `BurnAbilityCost` is a no-op in the base class. Costs are *checked* for you but never *paid*
> until you implement it. The caster calls it when the cast commits for abilities with **Burn Cost On
> Activation** on (the default); for the rest, trigger it from the graph with `Action.AbilityBurnCost` at
> the point in the cast where the cost should be spent.

Every host member is `virtual`, so a muzzle point, camera aim or casting gate is one override away.
Take the third route below — derive from `CAbilitySubject` and implement `IAbilityCasterHost` yourself —
only when you want to own the caster's `Init`, `Update` and teardown too, as
`Examples/Demo3P/Scripts/player/CPlayer3P.cs` does.

### Minimal caster subclass

```csharp
public class MyPlayer : CAbilitySubjectCaster
{
    [SerializeField] Transform _staffTip;
    float _mana = 100f;

    public override float GetResource(AFID r) => r == EMyResource.Mana ? _mana : 0f;

    public override bool BurnAbilityCost(CAbilityCaster c, CAbility ability)
    {
        foreach (CAbilityCost cost in ability.GetCosts())
            if (cost is CAbilityCost_Resource res && res.GetResource() == EMyResource.Mana)
                _mana -= res.GetValue();
        return true;
    }

    public override Vector3 GetHostAbilityCreationPoint(CAbilityCaster c) => _staffTip.position;

    public override bool CanStartCharging(CAbilityCaster c) => !HasEntityFlag(new AFID(EMyFlag.Stunned));

    public override void OnAbilityEvent(CAbilityCaster c, CAbilityCasterEvent evt)
    {
        if (evt is CAbilityCasterEvent_AbilityFinished f)
            _animator.SetBool("casting", false);
    }

    void Fire(uint abilityID, IAbilitySubject target)
        => UseAbility(abilityID, new CAbilityTargeting_Subject(target));
}
```

### Subject + your own caster host

Full control over the caster itself, at the cost of owning its `Init`, `Update` and `Shutdown` yourself:

```csharp
public class MyShooter : CAbilitySubject, IAbilityCasterHost
{
    [SerializeField] Transform _muzzle;
    [SerializeField] Camera _aimCamera;

    readonly CAbilityCaster _caster = new CAbilityCaster();

    protected override void Awake()
    {
        base.Awake();
        _caster.Init(this);
    }

    protected override void Update()
    {
        _caster.Update();
        base.Update();
    }

    protected override void OnDestroy()
    {
        _caster.Shutdown(!AbilityLifecycle.IsTearingDown(gameObject));
        base.OnDestroy();
    }

    public float   GetHostResource(CAbilityCaster c, AFID r)          => GetResource(r);
    public float   GetHostAttribute(CAbilityCaster c, AFID a)         => GetAttributeValue(a);
    public Vector3 GetHostPosition(CAbilityCaster c)                  => transform.position;
    public Vector3 GetHostAbilityCreationPoint(CAbilityCaster c)      => _muzzle.position;
    public Vector3 GetHostAbilityCreationDirection(CAbilityCaster c)  => _aimCamera.transform.forward;
    public bool    CanStartCharging(CAbilityCaster c)                 => !HasEntityFlag(new AFID(EMyFlag.Stunned));
    public bool    CheckAbilityCost(CAbilityCaster c, CAbility a)     { /* ... */ return true; }
    public bool    BurnAbilityCost(CAbilityCaster c, CAbility a)      { /* ... */ return true; }
    public void    OnAbilityEvent(CAbilityCaster c, CAbilityCasterEvent e) { /* ... */ }
}
```

---

## Extension helpers

`AbilitySubjectExtensions`, safe on a `null` receiver:

| Method | Purpose |
|---|---|
| `subject.IsNull()` | Destroyed-aware null check. **Always use this**, never `== null`. |
| `subject.GetTransform()` | The subject's `Transform`, or `null` when it is not component-backed. Only for parenting/following — read placement via `Position`/`Direction`. |
| `subject.GetDisplayName()` | Human-readable name for logs. |

---

## See also

- [Ability Caster](Ability-Caster)
- [Actions](Actions) — the event payloads that arrive at `HandleAbilityEvent`
- [Effects](Effects)
- [Relations & Target Filters](Relations-And-Target-Filters)
