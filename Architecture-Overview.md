# Architecture Overview

AbilityForge has two halves that never talk to each other directly:

- an **authoring** half — the Ability Graph editor, which reads schema files and writes a JSON library;
- a **runtime** half — the loader, library and cast machinery, which reads that JSON and knows nothing
  about the editor.

The `.aflibrary` file is the contract between them.

---

## Authoring flow

```mermaid
flowchart LR
    schema["*.afschema<br/>(built-in + your schemas)"] --> editor
    config[".afconfig<br/>core config"] --> editor
    editor["Ability Graph Editor<br/>(Window &gt; AbilityForge)"] --> lib[".aflibrary<br/>abilities + effects"]
    editor -.->|node positions| layout["{library}.layout.json~<br/>(editor only)"]
```

- The **schema** decides which nodes exist, what fields they have and how they are drawn.
  The built-in schema ships with the asset; your project schemas add or override entries.
- The **core config** decides which library file is edited and which id vocabularies the dropdowns offer.
- The **library** is the only file the game ships and loads.

## Runtime flow

```mermaid
flowchart TD
    loader["AbilityForgeCoreLoader<br/>(or your bootstrap)"] --> core["AbilityForgeCore.LoadConfig()"]
    core --> cfg["global params<br/>+ enum bindings"]
    core --> library["CAbilityLibrary"]
    library --> info["CAbilityInfo / CAbilityEffectInfo<br/>(one live copy per id)"]
    info --> tmpl["CAbility / CAbilityEffect<br/>template"]
```

## From library to a usable ability

```mermaid
flowchart TD
    caster["CAbilityCaster.AddNewAbility(id)"] --> find["CAbilityLibrary.FindAbilityByID(id)"]
    find --> info["CAbilityInfo"]
    info --> create["CAbilityInfo.CreateAbilityInstance()"]
    create --> ability["CAbility instance<br/>(in the caster's spellbook)"]
```

`CAbilityInfo` is the **single live copy** of an ability: id, display data, icon, global values. Each
caster owns its **own** `CAbility` instance, cloned from the info's template.

## From input to a cast

```mermaid
flowchart LR
    input["your input / AI"] --> targeting["build IAbilityTargeting<br/>(subject / position / direction)"]
    targeting --> use["caster.UseAbility(id, targeting)"]
    use --> checks["use checks<br/>(type, target, GCD, cooldown, cost, range)"]
    checks --> cast["CAbilityCast built"]
    cast --> exec["executor chain runs"]
```

---

## Cast lifecycle (caster-relative)

What `CAbilityCaster` does between `UseAbility` and the ability being available again:

```mermaid
flowchart TD
    A["UseAbility(id, targeting)"] --> B{"not casting<br/>+ IsAbilityAvailable<br/>+ CanUseAbility"}
    B -- fail --> Z1["return EAbilityUseResult"]
    B -- ok --> C["build CAbilityCast<br/>(source, targeting, attribute snapshot, base filter)"]
    C --> D{"ability activation condition"}
    D -- fail --> Z2["ConditionsNotMet"]
    D -- ok --> D2{"host.CanStartCharging"}
    D2 -- no --> Z3["CannotStartCharging"]
    D2 -- yes --> E["StartGCD"]
    E --> F["OnActivated actions"]
    F --> G["CommitAbilityUse<br/>(cost burned if flagged, cooldown activated)"]
    G --> H{"ability.GetExecutor"}
    H -- "no executor" --> K
    H -- "first link BREAKs" --> M
    H -- "executor" --> I["executor.Start()"]
    I --> J["executor.Update() each frame"]
    J --> L{"finished?"}
    L -- "success, has post" --> I
    L -- "success, chain end" --> K["OnFinished actions (isSuccess = true)"]
    L -- "break / fail" --> M["OnFinished actions (isSuccess = false)"]
    K --> N["cooldown ticks down<br/>OnAbilityCooldownEnd"]
    M --> N
```

Notes:

- The cooldown is committed **before** the executor chain runs, so a broken cast still costs the cooldown.
- `Update()` on the caster ticks cooldowns, the GCD and the currently running executor. Call it once per
  frame (`CAbilitySubjectCaster` already does).
- A caster runs **one** cast at a time. For parallel casts, give the entity several `CAbilityCaster`
  instances.

Full detail: [Ability Caster](Ability-Caster), [Executors](Executors).

---

## Effect lifecycle

```mermaid
flowchart TD
    A["Action.EffectApply"] --> B{"same-source instance<br/>already on target?"}
    B -- yes --> C["on-exists policy:<br/>DoNothing / Replace / Refresh"]
    B -- no --> D["CreateEffectInstance()<br/>InitEffect(cast)"]
    D --> E["subject.HandleAbilityEvent(ApplyEffect)"]
    E --> F["effect.OnApplied(subject)<br/>OnApply actions, timer starts"]
    F --> G["UpdateEffect() each frame<br/>timer ticks → OnTick<br/>effect actions update"]
    G --> H{"timer expired /<br/>stacks depleted?"}
    H -- "timer expired" --> I["OnExpire actions"]
    I --> J["subject removes it"]
    H -- "stacks depleted" --> J
    H -- "removed externally" --> J
    J --> K["OnRemove actions<br/>constant modifiers reverted"]
```

Full detail: [Effects](Effects).

---

## The key types

| Type | Lifetime | Role |
|---|---|---|
| `AbilityForgeCore` | app | Static holder of the parsed `.afconfig` and the active library. |
| `CAbilityLibrary` | app | Id → `CAbilityInfo` / `CAbilityEffectInfo` lookup. |
| `CAbilityInfo` | app | Single live copy of one ability: display data, global values, template. |
| `CAbility` | per owner | The caster's own copy: cost, range, cooldown, targeting type, action lists. |
| `CAbilityCaster` | per owner | Spellbook, cooldowns, GCD, the one in-flight cast. |
| `CAbilityExecutor` | per cast | One stage of the cast (charge, channel, delay, instant). Cloned per cast. |
| `CAbilityCast` | per cast | Live state threaded through every action and value. |
| `CAbilitySource` | per cast | Who the cast comes from; chains back to the original caster. |
| `IAbilityTargeting` | per cast | What the cast acts on. |
| `CAbilityAction` | shared | One step of work. Stateless per call. |
| `CAbilityEffect` | per application | A live effect on a subject: timer, stacks, effect actions. |
| `IAbilitySubject` | your object | Anything abilities can target. |

> **(!) Shared action lists.** Action lists on an ability, an executor or an effect are **shared by
> reference** between the template and every runtime clone. Do not mutate them at runtime unless that
> sharing is exactly what you intend — a change hits every instance of that ability, on every caster.

---

## Where state lives

- **Authored data** — the `.aflibrary` JSON. Never mutated at runtime.
- **Per-ability shared data** — `CAbilityInfo` (globals, display, required attributes).
- **Per-owner data** — the `CAbility` instance in the caster's spellbook, including its cooldown object.
  The caster's cooldown map is only an update list over those same objects, not a second copy.
  It is a runtime `ScriptableObject`, so it lives until the caster destroys it in `RemoveAbility` /
  `ClearSpellBook` / `Shutdown` — never until a scene change.
- **Per-cast data** — `CAbilityCast`: cast variables, the targeting and filter layers (scopes, cast layer,
  original), and optionally a snapshot of the caster's attributes.
- **Per-effect data** — the `CAbilityEffect` instance on the subject, with its own forked cast props.
