# Relations & Target Filters

Two independent axes decide whether a subject is a legal target:

- **Categories** — absolute, intrinsic tags carried by the subject itself (`player`, `prop`,
  `locked_object`, ...). They do not depend on who is asking.
- **Relations** — the disposition a **caster** holds toward a **target** (`self`, `ally`, `enemy`,
  `neutral`, ...). They are computed per caster-target pair.

Both axes live in `CTargetFilter` and combine with AND.

---

## `IAbilityRelationResolver`

```csharp
public interface IAbilityRelationResolver
{
    bool HasRelation(IAbilitySubject caster, IAbilitySubject target, AFID relation);
}
```

### Why it exists

How two entities relate — factions, teams, ownership, reputation, PvP flags, temporary charm effects — is
**your game's model**, not the asset's. AbilityForge ships no implementation on purpose: storing an
`ally` tag on a subject would be wrong the moment a second faction exists.

Relations are also **set-valued**: one pair may hold several at once (a caster is both `Self` and `Ally`
to itself, for instance). `HasRelation` answers one question at a time, which keeps it allocation-free on
the hot path — targeting loops and area queries call it per candidate.

### Installing one

```csharp
AbilityForgeCore.SetRelationResolver(myResolver);   // before or after LoadConfig
```

or point an `AbilityForgeCoreLoader`'s **Relation Resolver** slot at a component that implements it.

> **Without a resolver installed, relation-based filters can confirm nothing.** They fail closed for
> `Any` and `All`, and pass for `None`. Category-only filters keep working.

### Example

`Examples/Shared/Scripts/DemoRelationsResolver.cs` is a faction table:

```csharp
public bool HasRelation(IAbilitySubject caster, IAbilitySubject target, AFID relation)
{
    if (caster.IsNull() || target.IsNull()) return false;
    // Self is an extra relation, not a replacement: a caster is still its own ally.
    if (relation == Rel_Self) return ReferenceEquals(caster, target);
    return relation == Resolve(caster, target);
}
```

Its rules, in order: same object → also `Self`; either side factionless → `Neutral`; same faction →
`Ally`; pair listed in a symmetric table → that relation; otherwise `Neutral`.

---

## Categories

Categories live on the subject:

```csharp
protected List<AFID> _categoryTags = new();     // CAbilitySubject
public IReadOnlyList<AFID> CategoryTags();
public bool IsMatchingCategory(List<AFID> tags, ETagMatch mode = ETagMatch.Any);
```

Fill `_categoryTags` in your subclass — from a prefab field, a data table, whatever you already have. The
vocabulary is the `EntityCategory` enum binding.

---

## `CTargetFilter`

```csharp
public class CTargetFilter
{
    public List<AFID> categories;
    public ETagMatch  categoryMode = ETagMatch.Any;
    public List<AFID> relations;
    public ETagMatch  relationMode = ETagMatch.Any;

    public bool Match(IAbilitySubject caster, IAbilitySubject target);
    public CTargetFilter Clone();
}
```

| Match mode | Passes when |
|---|---|
| `Any` | at least one listed tag matches |
| `All` | every listed tag matches |
| `None` | no listed tag matches (a forbid-list) |

Rules:

- A null or destroyed target never matches.
- An **empty axis passes** — no constraint on that axis.
- A filter with **both axes empty matches any subject**; `CTargetFilter.Load` returns `null` for such a
  filter, and `null` is treated as "match any".
- Axes combine with **AND**.
- A null caster means no relation context: the relation axis fails closed for `Any`/`All` and passes for
  `None`.

In the graph these are the four flat fields on an ability, an aura, `Action.TargetsFilter` and
`Condition.TargetFilter`: **Target Categories**, **Category Match**, **Target Relations**,
**Relation Match**.

---

## The filter stack

A cast carries a **stack** of filters, not one filter. It is the same stack as the targeting one: every
layer holds a targeting, a filter, or both (see [Cast Context](Cast-Context-And-Sources#targeting-and-filter)).

```
original  →  the ability's own target filter (set when the cast is built; none for an effect cast)
cast      →  a filter set with Lifetime = Cast, or the one kept with Cast-lifetime targets
scopes    →  Action.TargetsFilter, Action.ToSource (self-only), and the filter in effect when any
             other scope was pushed
top       →  the filter every action currently resolves targets against
```

- `CAbilityCast.GetTargetFilter()` reads the top. `null` means "match any".
- `Action.TargetsFilter` runs its child actions under its filter. With **Lifetime = Cast** the filter
  also stays the cast's filter afterwards, until `Action.TargetingClean`.
- A filter **fully replaces** the current one for those child actions; it does not intersect with the
  one below.
- Targets collected with **Lifetime = Cast** keep the filter they were collected under, so a set of allies
  collected inside an ally-filter scope still resolves as allies after that scope has closed.
- `CAbilityCast.Fork()` / `Duplicate()` deep-clone the filters they copy, so a copy can never be mutated
  through a shared list reference.

This is how one ability hits enemies with the damage branch and allies with the heal branch:

```
Ability (targeting: Subject, filter: enemy)
└─ Executor.Instant
   ├─ Action.ApplyDamage            → uses the ability filter (enemy)
   └─ Action.TargetsFilter (ally)
      └─ Action.ToSubjectsInArea
         └─ Action.ApplyHealing     → uses the pushed filter (ally)
```

---

## Where filters are applied

| Site | Filter used |
|---|---|
| `CAbilityCaster.CanUseAbility` (pre-cast target validation) | the ability's own filter, against the caster directly |
| `IAbilityTargeting.GetTarget(cast)` | the cast's current filter (top of the stack) |
| Area queries (`CActionArea.GetEntities`) | the cast's current filter, unless a `filterOverride` is passed |
| `EffectAction.Aura` | the aura's **own** filter, passed as an override (effect-level, not a cast scope) |
| `Condition.TargetFilter` | its own filter, evaluated as a test rather than pushed |

---

## See also

- [Targeting](Targeting)
- [Cast Context & Sources](Cast-Context-And-Sources)
- [Enum Bindings](Enum-Bindings)
- [Node Reference](Node-Reference) — `Action.TargetsFilter`, `Condition.TargetFilter`
