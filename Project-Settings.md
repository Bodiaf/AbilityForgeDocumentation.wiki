# Project Settings

Project-wide AbilityForge preferences live in **`Project Settings > AbilityForge`** (also reachable from
`Window > AbilityForge > Settings`). Two groups: console verbosity and the action-area debug draw.

These are **project** settings, not per-ability data — nothing here is part of the `.afconfig` or the
`.aflibrary`. Gameplay parameters (GCD, iteration limit, physics mask, area query triggers) stay in the
[core config](Core-And-Config).

---

## Where they are stored

```
ProjectSettings/AbilityForgeSettings.asset
```

A plain YAML file beside Unity's own settings files, written through `ScriptableSingleton`. **Nothing is
added to your `Assets/` folder, no `Resources/` folder is created, and nothing ships with a player
build.** Check the file into source control along with the rest of `ProjectSettings/`.

The file is created the first time you change a value; before that the defaults below apply.

Because `ProjectSettings/` is not part of a build, `AbilityForgeSettings` is an **editor-only** type —
`#if UNITY_EDITOR`. Each group carries its own build behaviour, described below.

---

## Logging

| Field | Default | Meaning |
|---|---|---|
| **Debug Level** | `Warning` | Lowest severity AbilityForge prints to the console. |

`AFLog` gates every call on this level — it is a **threshold**, not a filter:

| Level | What reaches the console |
|---|---|
| `Info` | Everything, including informational chatter from loading and casting. |
| `Warning` | Warnings and errors. **Default.** |
| `Error` | Errors only. |
| `None` | Nothing. |

> **(!)** Replaces the old `ABILITYSYSTEM_DEBUG` scripting define symbol. If you added that define to
> `Project Settings > Player > Scripting Define Symbols` for an earlier version, remove it — nothing reads
> it any more. To get the old "debug build" behaviour back, set **Debug Level** to `Info`.

### In a player build

The settings page is editor and play-mode only. A build starts at `AFLog.DefaultLevel` (`Warning`) and
ignores the page. `AFLog.Level` is writable, so a bootstrap script, a console command or a QA build sets
it there:

```csharp
AFLog.Level = EAfLogLevel.Info;   // override, in the editor or in a build
AFLog.ResetLevel();               // back to the project setting / DefaultLevel
```

The override is per-session and is cleared on entering play mode.

### API

| Member | Description |
|---|---|
| `const EAfLogLevel DefaultLevel` | `Warning`. The level a player build starts at. |
| `static EAfLogLevel Level` | Active level. Reads the project setting in the editor, `DefaultLevel` in a build, unless an override was assigned. |
| `static void ResetLevel()` | Drops a runtime override. |
| `static bool IsEnabled(EAfLogLevel severity)` | True when a message of that severity would be printed. Test it on a hot path before building the message string. |
| `static void Log(EAfLogLevel severity, string)` | Logs at a severity chosen at runtime. `None` is ignored. |
| `static void Info(string [, Object context])` | Logged at level `Info`. |
| `static void Warning(string [, Object context])` | Logged at `Info` and `Warning`. |
| `static void Error(string [, Object context])` | Logged at `Info`, `Warning` and `Error`. |

---

## Action Area Debug

Draws the shape an area query just tested, so you can see what an AoE actually covered. Consumed by
`CActionAreaCircle`, `CActionAreaCone`, `CActionAreaLine` and `CActionAreaRay` through
`CActionAreaDebug`.

| Field | Default | Meaning |
|---|---|---|
| **Draw Areas** | `true` | Master switch. Off = the `CActionAreaDebug.Draw*` calls return immediately. |
| **Duration (ms)** | `2000` | How long a drawn shape stays on screen. |
| **Color** | yellow | Colour of the lines. |
| **Circle Segments** | `32` | Segments in a full circle (8–256). A cone uses a proportional slice. |

Lines are drawn with `Debug.DrawLine`: visible in the Scene view, and in the Game view while **Gizmos**
are on.

### In a player build

`Debug.DrawLine` never renders in a player, so every `CActionAreaDebug.Draw*` method is
`[Conditional("UNITY_EDITOR")]`. The calls — and the arguments they would have evaluated — are compiled
out of the callers entirely. The debug draw costs a build nothing at all, whatever the setting says.

> **(!)** These moved out of the `CActionAreaDebug` static fields. Code that used to set
> `CActionAreaDebug.Enabled = true` should change the setting instead — the members are now read-only
> views onto the project settings.

---

## See also

- [Core & Config](Core-And-Config) — the per-project gameplay parameters in the `.afconfig`.
- [Enums & Result Codes](Enums-And-Result-Codes) — `EAfLogLevel`.
- [Targeting](Targeting) — where area queries come from.
- [Ability Graph Editor](Ability-Graph-Editor) — the library layout file and whether it ships in a build.
