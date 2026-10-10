# Enums & Result Codes

Reference for the enums AbilityForge exposes. Namespace: `AbilityForge`.

---

## `EAbilityUseResult`

Returned by `CAbilityCaster.UseAbility`, `IsAbilityAvailable` and `CanUseAbility`. `Ok` means the cast
**started**, not that it finished.

| Value | Meaning |
|---|---|
| `Ok` | The cast started. |
| `NotInited` | The caster has no spellbook yet — nothing has been learned. |
| `NotLearned` | The ability is not in this caster's spellbook. |
| `NotFoundInLibrary` | The id does not exist in the loaded library. |
| `OnGCD` | The global cooldown is running and the ability respects it. |
| `OnCooldown` | The ability's own cooldown is running. |
| `NotEnoughResource` | `IAbilityCasterHost.CheckAbilityCost` refused. |
| `MismatchTargetingType` | The supplied targeting's subtype is not what the ability declares. |
| `WrongTargetTags` | The target did not pass the ability's base target filter. |
| `TargetTooClose` | Inside **Range Min**. |
| `TargetTooFar` | Outside **Range Max**. |
| `AbilityFailedActivation` | The executor chain aborted on a failed condition with `BREAK`. |
| `AlreadyCasting` | This caster already has a cast in flight. |
| `CannotStartCharging` | `IAbilityCasterHost.CanStartCharging` refused. |
| `ConditionsNotMet` | The ability's activation condition failed. |

---

## Targeting

### `EAbilityTargetBaseType`

| Value | Meaning |
|---|---|
| `Subject` | A single target subject. |
| `Position` | A point in the scene. |
| `Direction` | An origin plus an aim vector. |
| `Custom` | Your own targeting kinds. |
| `None` | Non-targeted ability. |

### `EAbilityTargetSubtypeInternal`

The built-in **AbilityTargetType** vocabulary. Bindable — but keep these members in order and value, and
add your own after them.

| Value | Produced by |
|---|---|
| `None` | no targeting — cast with `UseAbility(id)` / `null` targeting |
| `Subject` | `CAbilityTargeting_Subject` |
| `MultiSubject` | `CAbilityTargeting_MultiSubject` |
| `Self` | `CAbilityTargeting_Subject` constructed with the self subtype |
| `Position` | `CAbilityTargeting_Position` |
| `DirectionFixed` | `CAbilityTargeting_DirectionFixed` |
| `DirectionCaster` | `CAbilityTargeting_DirectionCaster` |
| `MultiPosition` | `CAbilityTargeting_MultiPosition` |
| `MultiDirectionFixed` | `CAbilityTargeting_MultiDirectionFixed` |
| `MultiDirectionCaster` | `CAbilityTargeting_MultiDirectionCaster` |

---

## Filtering

### `ETagMatch`

| Value | Passes when |
|---|---|
| `Any` | at least one listed tag matches |
| `All` | every listed tag matches |
| `None` | no listed tag matches (a forbid list) |

### `EAbilityRelationInternal`

The built-in **EntityRelation** vocabulary. Bindable, same ordering rule.

| Value | Meaning |
|---|---|
| `Self` | The caster is the target. Identity — no ownership graph needed. |
| `Ally` | |
| `Enemy` | |
| `Neutral` | |

Relations are set-valued: a pair can hold several at once. `Self` is an **extra** relation, not a
replacement — a caster is normally still its own ally.

### `EApplyerSourceFilter`

Which effect instances an effect-targeting action, value or condition matches, by **who applied them**.

| Value | Matches |
|---|---|
| `Any` | any applyer |
| `SameCurrent` | only the exact current source |
| `SameRoot` | any proxy of the same caster — the usual choice |

---

## Effects

### `EEffectVariant`

The built-in **EffectVariant** vocabulary. Bindable, same ordering rule.

| Value | Meaning |
|---|---|
| `Neutral` | Neither helpful nor harmful (markers, info effects). |
| `Positive` | Buff. |
| `Negative` | Debuff. |
| `Special` | Special-cased by your game. |

### `EEffectStacking`

| Value | Meaning |
|---|---|
| `None` | Does not stack. |
| `Common` | One shared stack count and one timer. |
| `Individual` | Each stack tracked with its own end time; the oldest expire first. |

### `CAbilityEffect.EEffectState`

`Inactive` → `Active` → `Expired` → `Removed`.

### `CAbilityEffect.EEffectRefresh` (flags)

| Flag | Effect |
|---|---|
| `Nothing` | — |
| `Timer` | Restart start/end time from the configured duration (added duration is dropped). The tick schedule is kept. |
| `CastProps` | Merge incoming cast props into the stored ones. |
| `AddStack` | Add stacks if the effect is stackable. |
| `ResetTickPhase` | Restart the tick schedule from now. |

### `EOnEffectExists`

Graph-side name `OnEffectExists`. Used by `Action.EffectApply` and `CAbilityCaster.ApplyEffect`.

| Value | Meaning |
|---|---|
| `DoNothing` | Skip the application. |
| `Replace` | Full-remove the existing instance (firing its On Remove), then add a new one. |
| `Refresh` | Refresh the existing instance per the refresh flags. |

### `EPeriodicTickType`

Which of a timer's three numbers is computed rather than authored.

| Value | Loaded | Computed |
|---|---|---|
| `None` | duration | — (no ticks) |
| `DynamicDuration` | period, count | duration |
| `DynamicCount` | duration, period | count |
| `DynamicPeriod` | duration, count | period |

### `EScopeLifetime`

How long the targeting or filter set by `Action.TargetsCollect` / `Action.TargetsFilter` lasts. See
[Cast Context & Sources](Cast-Context-And-Sources#targeting-and-filter).

| Value | Lasts |
|---|---|
| `Children` | While the node's child actions run. |
| `Cast` | Also for everything that runs later in the cast, until replaced or dropped by `Action.TargetingClean`. |

---

## Values

### `CAbilityValue.ESource`

| Value | Resolves to |
|---|---|
| `Caster` | The **current** source entity. For a proxied source (effect tick, aura) this is the effect bearer. |
| `Target` | The subject of the cast's current targeting (the innermost open scope). |
| `Root` | The **original** caster — the root of the source chain. |

Attributes are the exception: they always resolve through the root source, so `Caster` and `Root` are
equivalent for `Value.Attribute`.

### `EResourceGetterType`

Used by `Value.HP`.

| Value | Returns |
|---|---|
| `ValueCurrent` | Current value. |
| `ValueMax` | Maximum. |
| `ValueMissing` | Max − current. |
| `PercentCurrent` | Current / max. |
| `PercentMissing` | (Max − current) / max. |

### `ConditionCompare` (graph-side)

`Less`, `LessOrEqual`, `Greater`, `GreaterOrEqual`, `Equal`, `NotEqual`.

### `ConditionValueMode` (graph-side)

`Absolute` — compare the raw value. `Percent` — compare percent of max, `0..100`.

---

## Executors

### `CAbilityExecutor.EConditionFailBehaviour`

| Value | Meaning |
|---|---|
| `BREAK` | The cast ends; **On Finished** runs with `isSuccess = false`. |
| `SKIP` | Walk to the post executor and try that one instead. |

### `CAbilityExecutor_Manual.EWaitBehaviour`

| Value | Meaning |
|---|---|
| `Continue` | Wait timer elapsing counts as success. |
| `Break` | Wait timer elapsing counts as failure. |

---

## Cooldowns

### `CAbilityCooldown.State`

`Inactive` / `Active`.

### `CAbilityCooldown_Charges.ActivateBehaviour`

`ContinueCooldown` — keep the running refill on use. `InterruptCooldown` — stop it.

### `CAbilityCooldown_Charges.CooldownType`

`StartOnActivate` / `StartOnDepleted` / `Manual` — `Manual` never refills on its own; charges come back
only through `AddAbilityCharges`, and the ability is blocked at zero.

### `CAbilityCooldown_Charges.RestoreType`

`OneByOne` — one period restores one charge. `AllAtOnce` — one period restores all.

---

## Entities

### `CAbilityEntitySpawner.EInitialRotation`

`Default` (identity) / `AimFromCaster` / `AimToTarget`.

### `CAbilityEntitySpawner_Position.EAnchor`

`Target` / `Caster` / `Position` (offset used as raw world coordinates).

---

## Ids and configuration

### `EAbilityFieldType`

The nine bindable id vocabularies. These names are the keys of the config's `enum_bindings` block and the
names schema fields reference.

`Attributes`, `ResourceType`, `DamageType`, `EntityCategory`, `EntityRelation`, `AbilityTargetType`,
`EffectClass`, `EffectVariant`, `SubjectFlag`.

### `AFID.Type`

| Value | Meaning |
|---|---|
| `Null` | Invalid / unset. All `Null` ids are equal. |
| `String` | Named id, no numeric value. |
| `Enum` | Named **and** numeric — what a bound vocabulary produces. |

String- and enum-form ids with the same name compare equal and hash identically (the hash is the name's),
so they work as dictionary keys interchangeably. Two enum-form ids must also agree on the numeric value:
members with the same name from two different enums are different ids. `ToEnum<T>()` converts back by
name, falling back to the numeric value of an enum-form id.

### `AFValue.Type`

`None`, `Bool`, `Integer`, `Unsigned`, `Long`, `UnsignedLong`, `Float`, `Double`, `String`, `Vector2`,
`Vector3`.

### Internal id enums

`EAttributeTypeInternal`, `EAbilityResourceTypeInternal`, `EEffectClassTypeInternal`,
`EDamageTypeTypeInternal`, `EAbilityEventTypeInternal`. Negative values, so they never collide with project
ids.

`EAttributeTypeInternal` holds the ids of the cast variables the system writes. Each one reads as
`&{<member name>}`:

| Member | Value | Cast variable |
|---|---|---|
| `Unknown` | `-1` | — |
| `StacksCount` | `-2` | `&{StacksCount}`: stack count, on a stacking effect's stored cast props. |
| `MultitargetCount` | `-3` | `&{MultitargetCount}`: number of targets, inside `Action.MultitargetApplyForEach` and `Action.MultitargetApplyAndCycle`. |
| `MultitargetIndex` | `-4` | `&{MultitargetIndex}`: 0-based index of the current target, inside `Action.MultitargetApplyForEach`. |

Cached AFIDs for them are in `AFGlobals` (`stacksPropertyAFID`, `multitargetCountPropertyAFID`,
`multitargetIndexPropertyAFID`).

---

## Diagnostics

### `EAfLogLevel`

The console verbosity chosen in `Project Settings > AbilityForge`, read by `AFLog`. A threshold: every
message at or above the selected severity is printed. Declared in the runtime assembly, so it is usable
from a build through `AFLog.Level`.

| Value | What reaches the console |
|---|---|
| `Info` | Everything, including informational chatter. |
| `Warning` | Warnings and errors. **Default.** |
| `Error` | Errors only. |
| `None` | Nothing. |

---

## See also

- [Project Settings](Project-Settings)
- [Enum Bindings](Enum-Bindings)
- [Ability Caster](Ability-Caster)
- [Node Reference](Node-Reference)
