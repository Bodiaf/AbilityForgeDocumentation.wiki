# Schema Reference

A `.afschema` file is the **source of truth for the editor UI**: which nodes exist, what fields they have,
how those fields are drawn. AbilityForge's runtime code is the source of truth for *behaviour* — the
schema never affects what a node does, only how you author it.

Two kinds of schema:

- the **built-in** one, `Editor/AbilityGraph/base.afschema`, shipped with the asset;
- your **project** schemas, listed in the core config's `ability_graph_schema_paths` and cascaded on top.

Later schemas override earlier ones (last write wins), so a project schema can both add new nodes and
replace built-in ones.

---

## File layout

```json
{
  "schemaVersion": 1,
  "enums":  { },
  "nodes":  { }
}
```

The built-in schema additionally declares `systemEnums` and `categories`.

> **Project schemas may not declare `categories`.** Doing so is rejected with an error. Categories are
> the built-in schema's business.

Create one with `Assets/Create/AbilityForge/Ability Graph Schema`, then add it to the core config's
**Ability Graph Schemas** list.

---

## `enums`

Vocabularies the graph offers as dropdowns. Each entry is either a **string array** or a **link** to a C#
enum:

```json
"enums": {
  "WeaponClass": ["Sword", "Axe", "Bow"],
  "MyAttributes": { "$enum": "MyGame.EPlayerAttributes, MyGameAssembly" }
}
```

> A `$enum` link drives the **editor dropdown only**. For the runtime to resolve those ids as real enum
> values, bind the same vocabulary in the core config's `enum_bindings` — see
> [Enum Bindings](Enum-Bindings). The editor warns when a link has no matching config entry.

The core config's `enum_bindings` and `enum_aliases` are overlaid on top of whatever the schema declares,
so the config always wins.

## `systemEnums`

Built-in schema only, hand-edited only. These describe AbilityForge's internal vocabularies
(`TagMatch`, `EffectStacking`, `ApplyerSourceFilter`, ...) and mostly point straight at the library's own
enums with `$enum` links, so the schema does not have to mirror them by hand. `enum_bindings` cannot
target a system enum.

## `categories`

Built-in schema only. Each entry declares a polymorphic family:

| Key | Meaning |
|---|---|
| `description` | Prose. |
| `polymorphic` | The family selects a concrete node by a discriminator field. |
| `discriminatorField` | Which JSON key carries the discriminator (always `"type"`). |
| `abstract: true` | Internal base or inline-only block — left out of the Create menu. |
| `root: true` | Ability / Effect — created from the library list, not the Create menu. |

`categories` also drives the RMB → **Create** menu: every category with at least one concrete node gets a
submenu, **in declaration order**. A category that project nodes use without it being declared still
shows up — appended after the declared ones, alphabetically.

---

## `nodes`

One entry per node type. The key is the node id used everywhere else (`Action.ApplyDamage`,
`Value.Flat`, ...).

```json
"Action.MyThing": {
  "category": "Action",
  "discriminator": "MyThing",
  "group": "Apply",
  "inherits": "_AbilityActionBase",
  "label": "My Thing",
  "color": "#b04040",
  "_doc": "What this node does, shown as a tooltip.",
  "fields": [ ... ]
}
```

| Key | Meaning |
|---|---|
| `category` | Which family it belongs to. Decides which ports accept it. |
| `discriminator` | The value written as `"type"` in the library JSON. **Must match your `[CAbilityComponent("...")]` name.** |
| `group` | Optional submenu under the category in the Create menu. |
| `inherits` | Merge fields from a base node. |
| `hideFields` | Array of inherited field keys to drop entirely — not rendered, not serialized. |
| `label` | Display name on the node header. Defaults to the key. |
| `color` | Header colour, `#rrggbb`. |
| `abstract` | Internal base; not creatable. |
| `dataOnly` | No C# class: the owning node's `LoadJson` reads this node's fields itself, so no `[CAbilityComponent]` is needed and validation skips that check. Typical for plain-data children of a `nodeList` (e.g. **VFX Param**). |
| `_doc` | Prose tooltip. |
| `fields` | The field list. |

### Inheritance

`inherits` merges the base node's fields in. Two rules:

- a child `fields` entry with the **same `key`** as a base field **replaces it in place**, keeping the
  base's slot in the field order;
- `hideFields: ["someKey"]` drops an inherited field entirely.

The internal bases are `_AbilityBase`, `_EffectBase`, `_AbilityActionBase`, `_ExecutorBase`, `_TimerBase`,
`_ActionAreaBase`, `_CooldownBase`, `_EntityConfigBase`, `_EntitySpawnerBase`, `_TargetCollectorBase`,
`_TargetSorterBase`.

---

## Fields

```json
{
  "key": "damage",
  "kind": "abilityVariable",
  "label": "Damage",
  "default": 0,
  "_doc": "Amount dealt to each target."
}
```

| Key | Applies to | Meaning |
|---|---|---|
| `key` | all | The JSON key written into the library. |
| `kind` | all | How it is drawn and stored — see below. |
| `label` | all | Display label. Defaults to the key. |
| `default` | all | Value used when the field is absent. |
| `_doc` | all | Prose tooltip on the field. |
| `readonly` | all | Draw it disabled. |
| `help` | all | A help topic id from `help.json`, drawing a `[?]` button. |
| `enum` | `enum`, `tagList`, `flags` | Vocabulary name. |
| `values` | `enum` | Inline value list, instead of naming a vocabulary. |
| `multiline` | `string` | Draw as a multi-line text area. |
| `inline` | `nested` | Draw the child inline in the node body instead of as a port. The built-in schema uses it for the **Info** block (`nodeType: "Info"`), cooldowns, costs, timers and sorters. |
| `nodeType` | `nested` | Restrict the port to one node type. |
| `category` | `nested`, `nodeList` | Restrict the port to one category. Required for `nodeList`. |
| `resourceType` | `resourcePath`, `spritePath` | Asset type the picker filters on. |
| `valueLink` | `abilityVariable` | Category accepted by the paired link port. Defaults to `Value`. |
| `showIf` | all | Conditional visibility — one object or an array of `{ "field": "...", "equals": "..." }` / `{ "field": "...", "equalsAny": [...] }`. |

### Field kinds

**Scalars** — drawn inline:

| Kind | Control |
|---|---|
| `string` | Text field (multi-line with `multiline`). |
| `int`, `uint`, `float`, `double` | Numeric field. |
| `bool` | Toggle. |
| `enum` | Dropdown over `enum` or `values`. |
| `tagList` | Multi-select list over `enum`. |
| `flags` | Flag toggles over `enum`; stored as an array of strings. |
| `spritePath`, `resourcePath` | Asset picker writing a Resources-relative path. |
| `paramMap` | Editable name / type / value triples. |

**Variables** — a text field **plus** a Value link port:

| Kind | Behaviour |
|---|---|
| `abilityVariable` | Parsed at load: a number, `@{globalValue}`, `&{castVariable}`, or `${formula}`. A connected Value node overrides the string. Loads as `CAbilityVariable`. |

**Ports** — connections to child nodes:

| Kind | Accepts |
|---|---|
| `nested` | One child of the declared `category` (or `nodeType`). |
| `effectRef` | An effect id, drawn as a read-only ghost node. |
| `actionList` | An ordered list of `Action` nodes. |
| `conditionList` | `Condition` nodes. |
| `variableList` | `Value` nodes. |
| `modifierList` | `AttributeModifier` nodes. |
| `effectActionList` | `EffectAction` nodes. |
| `costList` | `Cost` nodes. |
| `nodeList` | Nodes of the field's declared `category` — any category, including one only your project schema defines. Stored as an array of child objects, each carrying its `type` discriminator. |

Use `nodeList` when you add a node family of your own: it needs no editor code. Its children either
have C# classes built by `CAbilityFactory` (tag them `[CAbilityComponent]`), or are marked `dataOnly` and
parsed by the owner. Example — the shared demo schema gives **Play My VFX** a list of `dataOnly`
**VFX Param** nodes:

```json
{ "key": "params", "kind": "nodeList", "category": "VFXParam", "label": "Params", "default": [] }
```

---

## Adding a custom node

Two halves, and they must agree on one string.

### 1. The runtime class

```csharp
using AbilityForge;
using Newtonsoft.Json.Linq;

[CAbilityComponent("Knockback")]      // ← the discriminator
public class CActionKnockback : CAbilityAction
{
    [SerializeField] private CAbilityVariable _force;
    [SerializeField] private bool _awayFromCaster;

    public override void LoadJson(JObject obj)
    {
        _force          = CAbilityVariable.Load(obj["force"], 0f);
        _awayFromCaster = obj["awayFromCaster"]?.Value<bool>() ?? true;
    }

    public override void CollectRequiredCasterAttributes(HashSet<AFID> outAttrs)
        => _force?.CollectRequiredCasterAttributes(outAttrs);

    public override bool ApplyAction(CAbilityCast cast) { /* ... */ return true; }
}
```

The factory registry is built once by reflection across **all loaded assemblies**, so your class registers
itself with no extra wiring. Reusing a built-in type name overrides it (last registration wins).

### 2. The schema node

```json
"Action.Knockback": {
  "category": "Action",
  "discriminator": "Knockback",
  "group": "Subject",
  "inherits": "_AbilityActionBase",
  "label": "Knockback",
  "color": "#7a5aa0",
  "_doc": "Pushes the target away from (or toward) the caster.",
  "fields": [
    { "key": "force", "kind": "abilityVariable", "label": "Force", "default": 5 },
    { "key": "awayFromCaster", "kind": "bool", "label": "Away From Caster", "default": true }
  ]
}
```

Add it to a project `.afschema`, list that schema in the core config, and the node appears under
RMB → **Create** → **Action** → **Subject**. No editor C# to write.

> **The two must match.** `discriminator` in the schema, `[CAbilityComponent("...")]` in C#. A mismatch
> means the graph writes a `"type"` the factory cannot resolve, and the loader logs
> `Unknown CAbilityAction type: ...`.

### Which base to inherit

| You are adding | `category` | `inherits` | Runtime base |
|---|---|---|---|
| An action | `Action` | `_AbilityActionBase` | `CAbilityAction` |
| A condition | `Condition` | *(none)* | `CCondition` |
| A value | `Value` | *(none)* | `CAbilityValue` |
| An area shape | `ActionArea` | `_ActionAreaBase` | `CActionArea` |
| An executor | `Executor` | `_ExecutorBase` | `CAbilityExecutor` |
| A timer | `Timer` | `_TimerBase` | `CAbilityTimer` |
| An effect action | `EffectAction` | *(none)* | `CAbilityEffectAction` |
| An entity config | `EntityConfig` | `_EntityConfigBase` | `CAbilityEntityConfig` |
| An entity spawner | `EntitySpawner` | `_EntitySpawnerBase` | `CAbilityEntitySpawner` |
| A cost | `Cost` | *(none)* | `CAbilityCost` |
| A cooldown | `Cooldown` | `_CooldownBase` | `CAbilityCooldown` |
| A target collector | `TargetCollector` | `_TargetCollectorBase` | `CAbilityTargetCollector` |
| A target sorter | `TargetSorter` | `_TargetSorterBase` | `CAbilityTargetSorter` |
| An ability subtype | `Ability` | `_AbilityBase` | `CAbility` |
| An effect subtype | `Effect` | `_EffectBase` | `CAbilityEffect` |

---

## Adding a custom field to an existing node

Override the node in your project schema, repeating its identity and adding the field. Because a child
field with a matching `key` replaces the base's in place, you can also retune an inherited field's label
or default:

```json
"Action.ApplyDamage": {
  "category": "Action",
  "discriminator": "ApplyDamage",
  "inherits": "_AbilityActionBase",
  "label": "Apply Damage",
  "fields": [
    { "key": "damageType", "kind": "enum", "enum": "DamageType", "label": "Damage Type", "default": "Fire" },
    { "key": "damage", "kind": "abilityVariable", "label": "Damage", "default": 0 },
    { "key": "armorPen", "kind": "abilityVariable", "label": "Armor Pen", "default": 0 },
    { "key": "modifyValueByStacks", "kind": "bool", "label": "Modify Value By Stacks", "default": true },
    { "key": "area", "kind": "nested", "category": "ActionArea", "label": "Area" }
  ]
}
```

A new field only reaches the runtime if something **reads** it: subclass the action, override `LoadJson`,
call `base.LoadJson(obj)` and read your key.

---

## Adding a custom enum

Three steps, depending on how far the vocabulary needs to reach:

1. **Editor-only** — declare it in your schema's `enums` (a string array or a `$enum` link) and point a
   field at it. The picked name is stored as a plain string.
2. **Editor-only, defined in the config** — add it to `enum_aliases` in the core config, and reference it
   by name from a schema field. No schema `enums` entry needed.
3. **Editor + runtime** — the vocabulary must be one of the nine built-in ones; bind it in
   `enum_bindings`. Ids then load as enum-form `AFID`s with real numeric values.

See [Enum Bindings](Enum-Bindings).

---

## The Schema Editor window

`Window > AbilityForge > Ability Schema Editor` edits the `nodes` block of the selected `.afschema`:
a filtered node list on the left, the selected node's full property set on the right. Edits stay in memory
until **Save** (`Ctrl+S`); **Reload** drops them. The `.afschema` inspector also has an **Open Schema
Editor** button that opens it on that file.

It is a convenience, not a requirement — a `.afschema` is plain JSON and hand-editing is fine.

---

## See also

- [Node Reference](Node-Reference)
- [Extending AbilityForge](Extending-AbilityForge)
- [Enum Bindings](Enum-Bindings)
- [Ability Graph Editor](Ability-Graph-Editor)
