# Core & Config

`AbilityForgeCore` holds the parsed core config and the active ability library for the lifetime of the
app. Everything else reads it through `AbilityForgeCore.Instance`.

---

## What it is (and is not)

- It is a **plain class with a static slot**, not a `MonoBehaviour` and not a scene component. There is
  nothing to drag onto a GameObject.
- It is filled by `AbilityForgeCore.LoadConfig(path)` and dropped by `AbilityForgeCore.Unload()`.
- At runtime it only **reads** the `.afconfig`. Editing happens in the editor inspector.
- Loading the same config path twice is a **no-op** unless you pass `forced: true`.
- Its statics are reset on entering play mode, so *Domain Reload = off* is safe.

---

## Loading

### Autoload — `AbilityForgeCoreLoader`

Drop the `AbilityForge Core Loader` component (**Add Component → AbilityForge**) on any GameObject in a
scene that uses abilities. It runs
at `[DefaultExecutionOrder(-100)]`, so the library is ready before other scripts query
`CAbilityLibrary.Instance`.

| Inspector field | Meaning |
|---|---|
| **Config (.afconfig)** | Resources-relative path (no extension) of the config to load. Picked with an object field. |
| **Force Reload** | Reload even if a core loaded from this same path already exists. |
| **Relation Resolver** | Optional component implementing `IAbilityRelationResolver`, installed on the core **before** the config loads. |

The Relation Resolver slot is typed as `MonoBehaviour` because Unity cannot serialize an interface
reference; a component that does not implement `IAbilityRelationResolver` is reported and ignored.

### Manual load

```csharp
AbilityForgeCore.SetRelationResolver(myResolver);              // before the config load
AbilityForgeCore.LoadConfig("Abilities/my_core", forced: false);
```

`SetRelationResolver` is safe to call **before** `LoadConfig` — the resolver is remembered and applied to
whatever core loads afterwards — and after it, which swaps the live one. Pass `null` to drop it.

### Unloading

```csharp
AbilityForgeCore.Unload();   // drops the core, its library, and the resolved enum bindings
```

---

## API

| Member | Description |
|---|---|
| `static AbilityForgeCore Instance` | The active core, or `null` when nothing is loaded. The first `null` read logs an error naming the missing setup step (once, re-armed by the next successful load). |
| `static bool LoadConfig(string path, bool forced = false)` | Loads `Resources/{path}.afconfig` and its library. Returns `true` on success, and also when a core is already loaded from that path (not forced — nothing is reloaded). Returns `false` for an empty path, a missing or unparsable config, or a library that fails to load; nothing is published then, so `Instance` stays `null`. |
| `static void Unload()` | Drops the core and its library. Safe when nothing is loaded. |
| `static void SetRelationResolver(IAbilityRelationResolver)` | Installs the relation resolver. Remembered across loads. |
| `string ConfigPath` | Resources-relative path this core was loaded from. |
| `CAbilityLibrary Library` | The loaded library. |
| `IAbilityRelationResolver RelationResolver` | Get/set the live resolver. |

Global parameters, all read-only:

| Property | JSON key | Default | Meaning |
|---|---|---|---|
| `GCD` | `gcd` | `0` | Global cooldown in ms, started by any ability with **Affect GCD** on. |
| `MaxActionIterations` | `max_action_iterations` | `256` | Ceiling on value-driven repeat counts (**DoXTimes**, **DoWithChance** extra rolls, **ChainSubject** hops, **RngPositions** points). A counter above it is clamped and the node warns once. `0` or less = no ceiling. |
| `AbilitySnapshotAttributes` | `ability_snapshot_attributes` | `false` | When on, caster attributes are snapshotted into the cast at cast start; when off, they are read live from the root source. |
| `AuraDefaultQueryPeriod` | `aura_default_query_period` | `500` | Default ms between aura area re-queries, used by auras with **Query Period** `< 0`. |
| `PhysicsMask` | `physics_mask` | `~0` | Layer mask used by area queries. Narrow it to your subject layer(s) — see [Area queries](#area-queries-layers-and-subject-lookup). |
| `AreaQueryTriggers` | `area_query_triggers` | `Ignore` | Whether area queries return trigger colliders: `Ignore`, `Collide`, or `UseGlobal` (follow `Physics.queriesHitTriggers`). |
| `SubjectLookupInParents` | `subject_lookup_in_parents` | `true` | Where a hit collider's subject is looked for: on its GameObject **or any parent** (`true`), or on the collider's **own GameObject only** (`false`, cheaper). |
| `AbilityLibraryPath` | `ability_library_path` | `Abilities/ability_library` | Resources-relative path of the `.aflibrary`. |
| `AbilityGraphSchemaPaths` | `ability_graph_schema_paths` | `[]` | Resources-relative paths of the project schemas the graph editor cascades on top of the built-in one. |

---

## Attribute snapshotting

With `ability_snapshot_attributes` **on**, `CAbilityCaster` reads every attribute the ability needs at
cast start and stores the values on the `CAbilityCast`. All values evaluated later in that cast — a
channel tick five seconds in, a DoT on a target — use those frozen numbers.

With it **off**, `CAbilityCast.GetCasterAttribute` reads the attribute live from the **root** source, so
buffs that land mid-cast change the outcome.

Which attributes to snapshot is worked out automatically: `CAbilityInfo.RequiredCasterAttributes` is
collected on load by walking the ability's actions, executors, values and referenced effects.

---

## Area queries: layers and subject lookup

Every area query (AoE splash, `Action.ToSubjectsInArea`, area and chain collectors, auras) runs a
physics overlap on **Physics Mask** (honouring **Area Query Triggers**), then maps each hit collider to the `IAbilitySubject` that owns it.

- **Put subjects on their own layer(s) and narrow the mask to them.** With the default `~0` (Everything)
  every floor, wall, prop and trigger inside the area is returned and looked up on every query — and a
  collider that belongs to no subject is the most expensive lookup, because it searches all the way up
  its hierarchy before giving up.
- **Area Query Triggers** (`area_query_triggers`) decides whether trigger colliders count. Keep the
  default `Ignore` unless your subjects are hit through triggers on purpose: with `Collide` (or
  `UseGlobal` while `Physics.queriesHitTriggers` is on, Unity's default) a subject's aggro sphere,
  interaction radius or pickup zone maps back to the subject, so any AoE that touches the trigger hits
  the subject from the trigger's full radius.
- **Subject Lookup In Parents** (`subject_lookup_in_parents`) picks where the owner is searched. Leave it
  on when colliders sit on child objects of the subject (hitboxes, a character's body parts). Turn it
  off when every subject collider is on the same GameObject as its subject component: the lookup then
  checks that one GameObject only.

The mapping is cached per collider by `AbilitySubjectResolver`, which you can also call from your own hit
detection (projectiles, hitscan, triggers) to get the same answer the areas get:

```csharp
IAbilitySubject subject = AbilitySubjectResolver.Resolve(hit.collider);   // null: not a subject
```

A destroyed subject is noticed automatically. Two runtime changes are not — call
`AbilitySubjectResolver.Invalidate(collider)` (or `InvalidateAll()`) after either:

- moving a collider from one subject's hierarchy to another's (for example a weapon changing hands);
- adding an `IAbilitySubject` component to an object that area queries have already hit.

The cache is swept of destroyed colliders on every scene unload and when it grows, and is cleared on
entering play mode. In the Profiler, area queries show up as `AbilityForge.AreaQuery`, with
`.Physics` and `.Resolve` children; the rest of its time is duplicate rejection and target filtering.

---

## The `.afconfig` file

Plain JSON, created by `Assets/Create/AbilityForge/Core Config`:

```json
{
  "gcd": 1000,
  "max_action_iterations": 256,
  "ability_snapshot_attributes": false,
  "aura_default_query_period": 500,
  "area_query_triggers": "Ignore",
  "subject_lookup_in_parents": true,
  "ability_library_path": "Abilities/ability_library",
  "ability_graph_schema_paths": [],
  "enum_bindings": {},
  "enum_aliases": {}
}
```

- `physics_mask` — an `int` layer mask. The template leaves it out (= Everything, `-1`); the inspector
  writes it on save.
- `enum_bindings` — built-in id vocabularies bound to your C# enums. Read by **both** the runtime loader
  and the graph editor. See [Enum Bindings](Enum-Bindings).
- `enum_aliases` — your own named enums for custom schema fields. **Editor-side only.**

Edit it through the inspector (select the asset, fill the sections, press `Save to File`), or edit the
JSON directly — they are the same file.

> **(!)** The config, the library and any schema you want at runtime must live under a `Resources/`
> folder. Both the graph editor and the runtime loader address them by Resources-relative path.

---

## The `.aflibrary` file

```json
{
  "effects":   [ /* effect entries */ ],
  "abilities": [ /* ability entries */ ]
}
```

Effects are loaded **first**, because abilities reference them by id.

Each entry carries `id`, `name`, an `info` block (display name, description, icon, advanced-description
flag), a `globalValues` object, and the type-specific fields the schema declares. The graph editor is the
intended way to write this file — see [Ability Graph Editor](Ability-Graph-Editor).

---

## Logging

`AFLog` prints everything at or above the **Debug Level** chosen in `Project Settings > AbilityForge`
(default `Warning`). It is not part of the `.afconfig` — it is a project-wide editor setting stored in
`ProjectSettings/`, so a player build starts at `AFLog.DefaultLevel` and is steered with `AFLog.Level`.
See [Project Settings](Project-Settings).

---

## See also

- [Project Settings](Project-Settings)
- [Enum Bindings](Enum-Bindings)
- [Abilities & Library](Abilities-And-Library)
- [Relations & Target Filters](Relations-And-Target-Filters)
