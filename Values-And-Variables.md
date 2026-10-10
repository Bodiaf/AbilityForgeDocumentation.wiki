# Values & Variables

Almost every number in an ability — damage, cast time, radius, duration, stack scaling — is an
**ability variable**, not a constant. You type it as a short string and it is parsed once at load into a
`CAbilityValue` tree that is evaluated per cast.

---

## The syntax

Any field drawn as **abilityVariable** in the graph accepts:

| Input | Becomes | Meaning |
|---|---|---|
| `13.37` | `CAbilityValue_Flat` | A plain number (invariant culture). |
| `@{base_damage}` | `CAbilityValue_Ref` | An ability/effect **global value**, by id. |
| `&{stored_var}` | `CAbilityValue_CastVariable` | A **cast variable**, by id. |
| `${ @{dmg} * (1 + &{stacks}) }` | `CAbilityValue_Formula` | An expression. |

Rules:

- A bare `@{}` or `&{}` must stand **alone** — nothing before or after it. Anything more needs `${...}`.
- Inside `${...}`: numbers, `+ - * / ( )`, unary minus, and `@{}` / `&{}` references. Nothing else — a
  stray character is a parse error, reported with its index.
- References inside a formula are rewritten to positional `$N` slots, deduped by first appearance.
- An empty or unparseable input falls back to the field's default and logs a warning.
- The JSON token may also be a plain number, or a nested value object — which is what the graph writes
  when you wire a **Value node** into the field's link port.
- Evaluation never throws. A formula that divides by zero yields `0` for that division; a `@{id}` with no
  matching global, or a cycle of globals referencing each other, yields `0`. Each broken formula or
  reference is reported to the console **once**, not on every tick.

Every abilityVariable field in the graph has both: a text box **and** a Value input port. Connecting a
node overrides the string.

### `CAbilityVariable` vs `CAbilityVariableBaked`

| Type | Behaviour |
|---|---|
| `CAbilityVariable` | Evaluated **every** time it is read. |
| `CAbilityVariableBaked` | Evaluated once on the first read; later reads return the cached number. |

Baked variables are used where a value must be locked in at stage start — cast time, wait time — so a
buff landing mid-cast cannot retroactively shorten it.

---

## Global values

A global value is a `CAbilityValue` defined **once** on an ability or effect and referenced by id from
anywhere inside it.

Create one by ticking the **Global** toggle on any Value node in the graph and giving it a **Value ID**.
The serializer stores it under the root's `globalValues` object; `Value.Ref` (`@{id}`) resolves it.

Why bother:

- one number, many uses — `@{damage}` in the action *and* `@{damage}` in the description;
- descriptions can only read **globals**, so anything a tooltip needs must be one;
- another ability can borrow it: `@{a42/dmg}` in a description.

Globals live on `CAbilityInfo` / `CAbilityEffectInfo` (the single live copy per id), not on the cloned
template. `CAbilityCast.globalsContainer` points at the right one, so `Value.Ref` resolves through the
cast.

---

## Cast variables

Per-cast scratch memory, written by actions and read as `&{name}`. See
[Cast Context & Sources](Cast-Context-And-Sources#cast-variables).

Some are written by the system:

| Variable | Written by | Value |
|---|---|---|
| **`StacksCount`** | a stackable effect, whenever its stack count changes | Stack count, on the effect's stored cast props. |
| **`MultitargetCount`** | `Action.MultitargetApplyForEach`, `Action.MultitargetApplyAndCycle` | Number of targets in the list, while the child actions run. |
| **`MultitargetIndex`** | `Action.MultitargetApplyForEach` | 0-based index of the current target, while the child actions run. |

```
${ @{power_per_stack} * &{StacksCount} }
${ @{damage} / &{MultitargetCount} }
```

The damage, healing and resource actions already multiply by `StacksCount` (**Modify Value By Stacks**, on
by default). Do not also write it into their expression unless you turn that flag off. See
[Effects › Stacking](Effects#stacking).

The multitarget variables exist only inside the node's child actions and are removed when it finishes.
They are not protected: a nested multitarget node, or a `CastVarSet` with the same name, overwrites them.
See [Node Reference › MultitargetApplyForEach](Node-Reference#actionmultitargetapplyforeach).

---

## `CAbilityValue`

```csharp
public abstract class CAbilityValue
{
    public abstract float Evaluate(CAbilityCast props);
    public virtual int GetInt(CAbilityCast props);           // rounded
    public virtual void CollectRequiredCasterAttributes(HashSet<AFID> outAttrs);
}
```

### The `Source` enum

Value nodes that read from a subject expose a **Source**:

| Source | Resolves to |
|---|---|
| `Target` | the subject of the cast's current targeting (the innermost open scope) |
| `Caster` | the **current** source entity — for a proxied source (effect tick, aura) this is the effect **bearer** |
| `Root` | the **original** caster: the root of the source chain |

> Attributes are the exception: `Value.Attribute` reads through `CAbilityCast.GetCasterAttribute`, which
> always resolves through the **root** source. `Caster` and `Root` are equivalent there, so a DoT ticking
> on an enemy still scales with the caster's spell power.

### Built-in value types

| Node | Returns |
|---|---|
| `Value.Flat` | A constant. |
| `Value.Range` | A random float in `[min, max]`, re-rolled on every evaluation. Parts: `min`, `max`. |
| `Value.Chance` | Rolls `Random.value` against **Chance**; each success adds 1. Chances above 1 buy extra whole rolls — crit-style multi-procs. Part: `chance`. |
| `Value.Formula` | An expression over `$N` slots. Written for you by the `${...}` syntax. |
| `Value.Ref` | Another global value, by id. |
| `Value.HP` | The source's HP, per **Mode** (`ValueCurrent`, `ValueMax`, `ValueMissing`, `PercentCurrent`, `PercentMissing`), scaled by **Percent**. Part: `percent`. |
| `Value.Resource` | A named resource on the source, scaled by **Percent**. Part: `percent`. |
| `Value.Attribute` | An attribute on the source, scaled by **Percent**. Preset (enum) or Custom (string) id. |
| `Value.EffectCount` | Active stack count of an effect on the source. |
| `Value.EffectCastVariable` | A cast variable stored on an effect instance (`0` when missing). |
| `Value.EffectAuraTargetsCount` | Tracked target count of an aura action on an effect. |
| `Value.AbilityCharges` | Current charges of the ability being cast. |
| `Value.TargetsCount` | Target count of the current targeting (`1` for single-target). |
| `Value.CastVariableValue` | A cast variable as a float (`0` when missing). |
| `Value.MinOf` | `Mathf.Min` of two nested values. A null child contributes 0. Parts: `var1`, `var2`. |
| `Value.MaxOf` | `Mathf.Max` of two nested values. A null child contributes 0. Parts: `var1`, `var2`. |

### Named parts

`IAbilityValueParts` lets a composite value expose named sub-numbers, read from descriptions as
`@{name:part}`:

| Value | Parts |
|---|---|
| `Value.Range` | `min`, `max` |
| `Value.MinOf` | `var1`, `var2` |
| `Value.MaxOf` | `var1`, `var2` |
| `Value.Chance` | `chance` |
| `Value.HP` | `percent` |
| `Value.Resource` | `percent` |
| `Value.Ref` | forwards to the referenced value's parts |

So `"Deals @i{damage:min}–@i{damage:max} fire damage"` prints a range without evaluating the roll.

Implement it on your own value types:

```csharp
public bool TryGetPart(string partName, CAbilityCast props, out float value)
{
    switch (partName)
    {
        case "min": value = _min; return true;
        case "max": value = _max; return true;
        default:    value = 0f;   return false;
    }
}
```

Keep part names lowercase and stable — descriptions reference them by name.

---

## Attribute modifiers

`CAttributeModifier` is one buff/debuff **term** on a subject:

| Member | Meaning |
|---|---|
| `uint Uid` | Stable id, assigned on first bake. The subject keys its modifier map by it. |
| `AFID Type` | Which attribute it targets. |
| `float Value` | The baked number. |
| `bool UpdateValue(CAbilityCast)` | Recomputes from the source variable. Returns `true` when the value changed or the uid was just assigned. |

Stack scaling lives in the modifier's **value expression**, not in a separate flag:

```
${ @{power_per_stack} * &{StacksCount} }
```

Graph nodes: `Modifier.Preset` (attribute picked from the `Attributes` enum) and `Modifier.Custom`
(free-form string id). Both are placed in `EffectAction.Constant`'s **Modifiers** list.

**How modifiers combine is your game's rule.** AbilityForge tells the subject which terms are active
through `AddAttributeModifier` / `UpdateAttributeModifier` / `RemoveAttributeModifier`; your
`GetAttributeValue` decides whether they add, multiply or cap.

---

## Required caster attributes

Every value, action, executor and effect declares the caster attributes it can read via
`CollectRequiredCasterAttributes`. `CAbilityInfo.Initialize()` walks the whole ability and stores the
union in `RequiredCasterAttributes`.

That set is what attribute **snapshotting** freezes at cast start (see
[Core & Config](Core-And-Config#attribute-snapshotting)). If you write a custom value or action that reads
an attribute and forget to declare it, snapshotting will read `0` for it.

---

## See also

- [Descriptions & Localization](Descriptions-And-Localization) — the `@{}` token formats
- [Cast Context & Sources](Cast-Context-And-Sources)
- [Effects](Effects)
- [Node Reference](Node-Reference) — `Value.*`, `Modifier.*`
