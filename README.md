# AbilityForge — Documentation

Data-driven ability/skill system for Unity with a visual graph editor.

**Published manual: <https://github.com/Bodiaf/AbilityForgeDocumentation/wiki>** — also reachable in Unity
from `Help > AbilityForge > Documentation`.

This folder is the source of that wiki. Every `.md` file here is one wiki page; page names match file
names with `-` for spaces (`Ability-Caster.md` → *Ability Caster*).

**Start at [Home](Home)** — or with [Getting Started](Getting-Started) if you just want it running.

## Pages

| | |
|---|---|
| [Home](Home) | Index. |
| [Getting Started](Getting-Started) | Minimal integration, step by step. |
| [Architecture Overview](Architecture-Overview) | How the pieces fit together, with flow diagrams. |
| [Core & Config](Core-And-Config) | `AbilityForgeCore`, `.afconfig`, scene loading. |
| [Project Settings](Project-Settings) | `Project Settings > AbilityForge`: debug level, action-area debug draw. |
| [Enum Bindings](Enum-Bindings) | Binding your C# enums to AbilityForge id vocabularies. |
| [Relations & Target Filters](Relations-And-Target-Filters) | `IAbilityRelationResolver`, categories vs relations. |
| [Ability Subjects](Ability-Subjects) | `IAbilitySubject`, `CAbilitySubject`, `CAbilitySubjectCaster`. |
| [Ability Caster](Ability-Caster) | Spellbook, cast lifecycle, cooldowns, events. |
| [Abilities & Library](Abilities-And-Library) | `CAbilityLibrary`, `CAbilityInfo`, `CAbility`. |
| [Executors](Executors) | The cast stage chain. |
| [Cast Context & Sources](Cast-Context-And-Sources) | `CAbilityCast`, `CAbilitySource`. |
| [Targeting](Targeting) | Targeting types, collectors, sorters. |
| [Actions](Actions) | `CAbilityAction`, `CAbilityActionEvent`. |
| [Values & Variables](Values-And-Variables) | The `@{}` / `&{}` / `${}` syntax. |
| [Effects](Effects) | `CAbilityEffect`, stacking, periodic / constant / aura. |
| [Entities](Entities) | `IAbilityEntity`, configs, spawners. |
| [Descriptions & Localization](Descriptions-And-Localization) | Tooltip text and `IAbilityTextProvider`. |
| [Ability Graph Editor](Ability-Graph-Editor) | The authoring window. |
| [Node Reference](Node-Reference) | Every built-in node. |
| [Schema Reference](Schema-Reference) | `.afschema` format, custom nodes and fields. |
| [Extending AbilityForge](Extending-AbilityForge) | Custom actions, values, conditions, entities. |
| [Enums & Result Codes](Enums-And-Result-Codes) | Enum reference. |
| [Examples](Examples) | What ships in `Examples/`. |


## Package layout

- `Scripts/` — runtime library. Assembly and namespace: `AbilityForge`.
- `Editor/` — inspectors, importers, the `Create/AbilityForge/*` template menu. Assembly:
  `AbilityForge.Editor`.
- `Editor/AbilityGraph/` — the node-graph editor. Assembly and namespace: `AbilityForge.Editor.Graph`.
- `Editor/Setup/` — reports missing package dependencies and opens the Package Manager on them.
  Assembly and namespace: `AbilityForge.Editor.Setup` (references nothing, so it compiles when
  everything else is switched off).
- `Examples/Shared/` — assets used by all demos. Assembly: `AbilityForge.Examples.Shared`.
- `Examples/DemoRPG/` — top-down RPG demo. Assembly: `AbilityForge.Examples.DemoRPG`.
- `Examples/Demo3P/` — third-person action demo. Assembly: `AbilityForge.Examples.Demo3P`.
- `Examples/DemoArena/` — benchmark / stress demo. Assembly: `AbilityForge.Examples.DemoArena`.

All demo scripts share the `AbilityForge.Examples` namespace.

> **(!)** Remove `Examples/` before you build and ship your game. Demo content sits under `Resources/`
> folders, which Unity always includes in player builds. See [Examples](Examples).

## Requirements

- Unity 6.0 LTS (6000.0) or newer (C# 9, `[SerializeReference]`).
- `com.unity.nuget.newtonsoft-json` — runtime + editor JSON parsing. Installed automatically on import.
- Demos only: `com.unity.inputsystem` (installed automatically on import; *Active Input Handling* must
  include the Input System), URP, and TMP Essential Resources.

If a required package is missing, AbilityForge assemblies are switched off rather than failing to
compile. `Help > AbilityForge > Show Missing Dependencies` opens the Package Manager on them; install
them from there.

## Support

`ats.bodiaf@gmail.com`
