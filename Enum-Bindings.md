# Enum Bindings

AbilityForge identifies attributes, resources, damage types, factions and so on with `AFID` — a tagged id
that holds a name, or a name plus an enum value. **Enum bindings** tell AbilityForge which of *your* C# enums
backs each of its id vocabularies, so those ids load as real enum values instead of loose strings.

---

## Why it matters

| | Bound | Unbound |
|---|---|---|
| Id form | `AFID.Type.Enum` | `AFID.Type.String` |
| Numeric value | carried — the enum member's own value | none |
| Compare by name (`id == "Mana"`, `id == EMyResource.Mana`, `Dictionary<AFID, …>`) | works | works |
| `ToEnum<T>()` | works | works if the name matches a member |

So: name comparisons work either way — a String-form and an Enum-form id with the same name are equal and
hash alike. Bind a vocabulary if your code **relies on the numeric value** carried by the id (arrays,
switches, network packing). A binding also gives the graph a dropdown of your enum's members, and the
loader warns (once per value) about a library id your enum does not declare — that id then loads as if
the vocabulary were unbound.

Unbound here means String-form for the project vocabularies. The three
[internal-backed vocabularies](#the-three-internal-backed-vocabularies) are different: an unbound
`AbilityTargetType`, `EntityRelation` or `EffectVariant` id that names a built-in member loads in
Enum-form from the internal enum, and only an unknown name falls back to String-form.

---

## The two blocks

Both live in the `.afconfig`, edited from the asset's inspector or by hand.

### `enum_bindings` — built-in vocabularies

The nine vocabularies AbilityForge itself knows. They are always listed in the inspector; only ticked rows
are written to the file.

```json
"enum_bindings": {
  "Attributes":   "MyGame.EPlayerAttributes, MyGameAssembly",
  "ResourceType": "MyGame.EPlayerResource, MyGameAssembly"
}
```

Keys are `EAbilityFieldType` member names — the same names the Ability Graph schema uses in its `enums`
block:

| Key | Used for |
|---|---|
| `Attributes` | Character attributes (strength, spell power, ...). |
| `ResourceType` | Ability costs and resource actions (mana, energy, rage, ...). |
| `DamageType` | Damage classification on `Action.ApplyDamage`. |
| `EntityCategory` | Absolute subject tags (player, prop, locked_object, ...). |
| `EntityRelation` | Caster-relative disposition (self, ally, enemy, neutral, ...). |
| `AbilityTargetType` | Targeting subtype declared by an ability. |
| `EffectClass` | Effect classification used by *Remove Effects By Class*. |
| `EffectVariant` | Positive / negative / neutral / special. |
| `SubjectFlag` | Subject flags added and removed by actions. |

Both the runtime loader and the graph editor read this block, so the dropdowns and the loaded ids always
agree.

### `enum_aliases` — your own vocabularies

For anything AbilityForge has no vocabulary for:

```json
"enum_aliases": {
  "WeaponClass": "MyGame.EWeaponClass, MyGameAssembly"
}
```

A schema field references an alias by name and the graph offers that enum's members as its dropdown:

```json
{ "key": "weaponClass", "kind": "enum", "enum": "WeaponClass" }
```

Aliases are **editor-side only**. The picked name is stored in the library as a plain string, and
AbilityForge never resolves it — whatever custom action, value or condition reads that field decides what
the string means.

An alias does **not** need to be declared in the `.afschema`: the config injects it straight into the
graph's enum table.

> **Caveat.** The Schema Editor's *Enum* dropdown only lists enums declared in schema files, so an alias
> has to be typed into that field by hand. The graph itself then shows the dropdown normally.

---

## Binding from the inspector

1. select the core config in the Project tab
2. expand the **Enum Bindings** block
3. tick the checkbox next to the vocabulary you want bound
4. press the `...` button and select the C# enum, or type its assembly-qualified name
   (`MyGame.EMyEnum, MyGameAssembly`)
5. the row shows the resolved values, or an error if the type cannot be found
6. press `Save to File`

Unticked rows are not written to the file.

Adding an alias: press `+ Add Enum Alias`, fill **Enum alias** (the name schema fields reference) and
**Enum bind** (the C# enum whose members become the dropdown values), then `Save to File`.

---

## AFID fields in your own components

An `AFID` field on your own MonoBehaviour or ScriptableObject is editable in the inspector:

```csharp
[SerializeField] AFID _anyId;                                                   // text field
[SerializeField, AFIDField(typeof(EPlayerResource))] AFID _resource;            // dropdown
[SerializeField, AFIDField(typeof(EMyCategory), AllowCustom = true)] List<AFID> _tags; // dropdown + text
```

| Field | Shows | Stores |
|---|---|---|
| no attribute | a text field (empty = none) | a String-form id |
| `[AFIDField(typeof(E))]` | a dropdown of `E`'s members, in declaration order | an Enum-form id, the same as a bound vocabulary loads |
| `AllowCustom = true` | the dropdown plus a text field | a member name typed into the text field → Enum-form; any other name → String-form |

Both forms compare equal to library ids with the same name, so either one works as a dictionary key.
Use the attribute when your code reads the numeric value (`ToEnum<T>()`, arrays, switches).

If a stored name is no longer in the enum, or the enum was renumbered after the value was picked, the
dropdown shows it with `⚠` until you pick a new value.

`AFIDField` only affects the inspector, and the enum does not have to be bound in the config. Bind it as
well if the library should load those ids as Enum-form too.

The Demo3P fuel bar (`CPlayer3PTurboFuelBarUI`) uses `[AFIDField(typeof(E3P_Resource))]`.

---

## Precedence

The config **overrides** whatever the `.afschema` declares, and the Ability Graph reads the same bindings.
A schema `$enum` link with no matching config entry only affects the editor — the graph will show the
dropdown, but the runtime will load those ids as strings. The editor warns about this case.

---

## The three internal-backed vocabularies

`AbilityTargetType`, `EntityRelation` and `EffectVariant` replace an **internal AbilityForge enum**.
Binding them is allowed — a project may want to extend them — but:

> **(!) Keep the existing members in their current order and with their current values, and add your own
> after them.** Reordering or renumbering them breaks the library's internal comparisons.

The inspector marks these rows with `[!]`.

The members you must preserve:

```csharp
public enum EAbilityTargetSubtypeInternal
{
    None, Subject, MultiSubject, Self, Position,
    DirectionFixed, DirectionCaster, MultiPosition,
    MultiDirectionFixed, MultiDirectionCaster,
}

public enum EAbilityRelationInternal { Self, Ally, Enemy, Neutral }

public enum EEffectVariant { Neutral, Positive, Negative, Special }
```

---

## IL2CPP

A type named only by a string is invisible to the managed linker, so with *Managed Stripping Level* at
Medium or High an enum your code never references is removed from the player. Mark every bound enum
`[Preserve]` (or list it in a `link.xml`):

```csharp
[UnityEngine.Scripting.Preserve]
public enum EPlayerResource { MANA, ENERGY, SPIRIT }
```

An unresolvable binding is reported as an **error** at config load, not silently ignored. See
[Player builds](Extending-AbilityForge#player-builds-il2cpp) for what AbilityForge keeps on its own.

---

## Resolution order

`AbilityForgeCore.LoadConfig` parses the config — including `enum_bindings` — **before** it loads the
library, so every id the library resolves already sees the bindings. Each binding is resolved once: the
type is looked up, its members are read, and a name → `AFID` table is prebuilt. Nothing reflects during
library load.

---

## See also

- [Core & Config](Core-And-Config)
- [Schema Reference](Schema-Reference)
- [Relations & Target Filters](Relations-And-Target-Filters)
