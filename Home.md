# AbilityForge

Data-driven ability / skill system for Unity, authored in a visual node graph and loaded at runtime from
plain JSON files.

- **Author abilities in a graph** — the Ability Library Editor writes a `.aflibrary` file; no scriptable
  object per spell, no recompile per balance change.
- **Plug into your own entities** — `IAbilitySubject` is the only contract AbilityForge needs from your
  characters, props and hazards.
- **Extend in C#** — new actions, values, conditions, timers, entities and spawners register themselves
  through one attribute.

---

## Start here

| Page | What it covers |
|---|---|
| **[Getting Started](Getting-Started)** | Minimal integration: packages, config files, subjects, relation resolver, first ability. |
| **[Architecture Overview](Architecture-Overview)** | How the pieces fit together, with the authoring and runtime flows. |

## Runtime

| Page | What it covers |
|---|---|
| [Core & Config](Core-And-Config) | `AbilityForgeCore`, the `.afconfig` file, scene loading, global parameters. |
| [Project Settings](Project-Settings) | `Project Settings > AbilityForge`: console debug level, action-area debug draw. |
| [Enum Bindings](Enum-Bindings) | Binding your project's C# enums to AbilityForge id vocabularies. |
| [Relations & Target Filters](Relations-And-Target-Filters) | `IAbilityRelationResolver`, categories vs relations, `CTargetFilter`. |
| [Ability Subjects](Ability-Subjects) | `IAbilitySubject`, `CAbilitySubject`, `CAbilitySubjectCaster`. |
| [Ability Caster](Ability-Caster) | Spellbook, cast lifecycle, cooldowns, GCD, caster events. |
| [Abilities & Library](Abilities-And-Library) | `CAbilityLibrary`, `CAbilityInfo`, `CAbility`, costs and cooldowns. |
| [Executors](Executors) | The cast stage chain: Instant, Timer, Discharge, Manual. |
| [Cast Context & Sources](Cast-Context-And-Sources) | `CAbilityCast`, cast variables, targeting and filter layers, `CAbilitySource`. |
| [Targeting](Targeting) | Targeting types, multi-targeting, collectors, sorters. |
| [Actions](Actions) | `CAbilityAction`, `CAbilityActionEvent`, how an action reaches a subject. |
| [Values & Variables](Values-And-Variables) | The `@{}` / `&{}` / `${}` syntax, `CAbilityValue`, formulas, globals. |
| [Effects](Effects) | `CAbilityEffect`, `CAbilityEffectInfo`, stacking, periodic / constant / aura. |
| [Entities](Entities) | `IAbilityEntity`, entity configs and spawners (projectiles, zones, summons). |
| [Descriptions & Localization](Descriptions-And-Localization) | Tooltip text, `@{}` / `#{}` tokens, `IAbilityTextProvider`. |

## Authoring

| Page | What it covers |
|---|---|
| [Ability Graph Editor](Ability-Graph-Editor) | The Ability Library window, graph navigation, saving, validation. |
| [Node Reference](Node-Reference) | Every built-in node, by category, with its parameters. |
| [Schema Reference](Schema-Reference) | `.afschema` format, custom nodes, custom fields, enum aliases. |
| [Extending AbilityForge](Extending-AbilityForge) | Writing your own actions, values, conditions, entities in C#. |

## Reference

- [Enums & Result Codes](Enums-And-Result-Codes) — `EAbilityUseResult`, tag match modes, effect enums.
- [Examples](Examples) — what ships in `Examples/`, and which demo shows what.

---

## Requirements

- Unity 6.0 LTS (6000.0) or newer.
- `com.unity.nuget.newtonsoft-json` — required (runtime and editor JSON parsing). Installed
  automatically on import.
- Demos only: `com.unity.inputsystem` (installed automatically on import; *Active Input Handling* must
  include the Input System), URP, and TMP Essential Resources.

If a required package is missing, AbilityForge assemblies are switched off rather than failing to
compile. `Help > AbilityForge > Show Missing Dependencies` opens the Package Manager on them; install
them from there.

## Support

`ats.bodiaf@gmail.com`
