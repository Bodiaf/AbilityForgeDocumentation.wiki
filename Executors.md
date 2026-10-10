# Executors

An **executor** is one stage of a cast: a charge-up, a channel, an instant burst, a wait-for-input hold.
Executors form a **chain** through their `postExecutor` link, so a complex ability is several simple
stages in sequence.

```
Ability
└─ Executor.Timer  (1.5 s cast)
   └─ postExecutor: Executor.Instant  (the payload)
      └─ postExecutor: Executor.Discharge  (3 s of ticks)
```

Key properties:

- **Temporary.** The template is authored; every cast clones it and runs the clone. Template fields stay
  untouched.
- **Chainable.** Each link is tried in order; a link can be skipped or can abort the whole chain.
- **Self-timed.** Each concrete type drives its own timing from `Update()`, which the caster ticks.

> **(!)** An executor's action lists are **shared by reference** between the template and every clone.
> Do not mutate them at runtime unless that sharing is intended.

---

## Common fields

Every executor inherits these (`_ExecutorBase` in the schema):

| Field | Graph label | Meaning |
|---|---|---|
| `_condition` | **Condition** | Optional condition checked **before** this stage is cloned and run. `null` = always runs. Even on the first stage it runs **after** the cast has committed — see [Chain semantics](#chain-semantics). |
| `_onFailedCondition` | **On Failed Condition** | `BREAK` — the cast ends, **OnFinished** runs with `isSuccess = false`. `SKIP` — walk to `postExecutor` and try that one instead. |
| `_canContinue` | **Can Continue** | When `true`, `Continue()` advances this stage to success early. When `false`, `Continue()` is a no-op. |
| `_breakOnInvalidTarget` | **Break On Invalid Target** | When `true`, the stage breaks (`isSuccess = false`) as soon as the cast's current targeting is no longer valid — e.g. the target subject died. A multitarget counts as valid while any of its targets is left (`HasValidTarget()`), not just the current one. Checked on `Start` (before start actions) and every `Update`. Used by **Timer** and **Discharge**; hidden on Instant and Manual. |
| `_postExecutor` | **Post Executor** | The next link. Requested by the caster after this stage finishes **successfully**. |

## Common API

| Member | Description |
|---|---|
| `bool GetExecutor(CAbilityCast, bool checkSelf, out CAbilityExecutor)` | Walks the chain from here, returns the first link (as a clone) whose condition passes. Returns `false` only when a failed self-condition with `BREAK` aborts the chain. |
| `bool GetNextExecutor(out CAbilityExecutor)` | Convenience for the caster: the next link after this one. |
| `void Init(CAbilityCast)` | Binds the cast props to the clone. |
| `void Start(IAbilityExecutorHost)` | Begins the stage. Binds the host and calls `OnAbilityExecutorStarted` on it. |
| `void Update()` | Ticked once per frame by the caster. |
| `void Break()` | Stops the stage and finishes with `isSuccess = false`. |
| `bool Continue()` | Advances to success early, if `_canContinue`. |
| `void CollectRequiredCasterAttributes(HashSet<AFID>)` | Gathers attributes from this stage's actions and the rest of the chain. |
| `CAbilityExecutor PostExecutor` | The template's next link. |

`IAbilityExecutorHost` — implemented by `CAbilityCaster` — is how a stage reports back:

| Callback | Raised from | The caster's reaction |
|---|---|---|
| `OnAbilityExecutorStarted(executor)` | `Start()` | Raises `CAbilityCasterEvent_AbilityExecutorStarted`. |
| `OnAbilityExecutorFinished(executor, isSuccess)` | `Finished()`, on success and on `Break()` alike | Raises `CAbilityCasterEvent_AbilityExecutorFinished`, then starts the next link or finishes the cast. |

The base `Start(host)` binds `_host` and fires `OnAbilityExecutorStarted` for you.

> **(!)** A custom executor that overrides `Start` **must** call `base.Start(host)` — or bind `_host`
> itself and call `_host?.OnAbilityExecutorStarted(this)`. Skip it and no `ExecutorStarted` event is
> raised; leave `_host` unset and `Finished()` never reaches the caster either, so the cast hangs until
> something breaks it.

---

## The four built-in executors

### `Executor.Instant` — `CAbilityExecutor_Instant`

Fires its action list on `Start` and completes in the same frame. No timing.

| Field | Meaning |
|---|---|
| **Actions** | Run on success. |

Use it as the payload stage after a cast timer, or on its own for a hitscan/melee ability. An ability with
**no** executor at all behaves similarly (OnActivated → OnFinished), but gives you no separate action list
or condition.

### `Executor.Timer` — `CAbilityExecutor_Timer`

Cast-time stage: waits a fixed time, then finishes.

| Field | Meaning |
|---|---|
| **Casting Time (ms)** | An [ability variable](Values-And-Variables), so it can scale with attributes. Baked at first read. |
| **On Start** | Fired when the stage begins. |
| **On Finished** | Fired only on success. |

`GetProgress()` returns `0..1` — drive a cast bar with it:

```csharp
if (caster.GetCurrentExecutor() is CAbilityExecutor_Timer t)
    _bar.fillAmount = t.GetProgress();
```

Breaking during the wait finishes with `isSuccess = false` and does **not** run the finished actions.

### `Executor.Discharge` — `CAbilityExecutor_Discharge`

Channel-style stage: runs a `CAbilityTimer` that fires tick actions on each tick and finishes when the
timer expires.

| Field | Meaning |
|---|---|
| **Discharge Timer** | A polymorphic [timer](#timers) — duration, tick period and tick count. |
| **On Discharge Start** | Fired when the channel begins. |
| **On Discharge Tick** | Fired on every tick. |
| **On Discharge Finished** | Fired only when the timer runs out normally. |

`Break()` stops the timer and finishes with `isSuccess = false` — **no** finished actions. `GetProgress()`
returns `0..1` across the channel.

### `Executor.Manual` — `CAbilityExecutor_Manual`

Waits for an external `Continue()` or `Break()` call — a second button press, an animation event, a hit
confirmation. `canContinue` is forced `true`.

| Field | Meaning |
|---|---|
| **Wait Time (ms)** | Optional auto-finish timer. `<= 0` disables it: the stage waits indefinitely. |
| **Wait Behaviour** | Applied when the wait time elapses. `Continue` → success + **On Continue**. `Break` → failure + **On Break**. |
| **On Start** | Fired when the stage begins. |
| **On Continue** | Fired on `Finished(true)` — external `Continue()`, or the timer with `Continue` behaviour. |
| **On Break** | Fired on `Finished(false)` — external `Break()`, or the timer with `Break` behaviour. |

Drive it from your input code:

```csharp
if (Input.GetButtonDown("Fire") && caster.IsCasting)
    caster.TryContinueCurrentCast();
```

---

## Chain semantics

```mermaid
flowchart TD
    A["ability.GetExecutor(cast)"] --> B{"link condition"}
    B -- pass --> C["clone + Init + return it"]
    B -- "fail, BREAK" --> D["return false<br/>→ AbilityFailedActivation"]
    B -- "fail, SKIP" --> E["try postExecutor"]
    E --> B
    C --> F["Start → Update... → Finished"]
    F -- success --> G["GetNextExecutor"]
    G --> B
    F -- failure --> H["cast finishes, isSuccess = false"]
    G -- "no more links" --> I["cast finishes, isSuccess = true"]
```

- A condition is evaluated **once**, when the link is about to start.
- `SKIP` walks forward; `BREAK` stops everything.
- The chain ending naturally is a **success**; a break anywhere is a **failure**.
- Either way, the ability's **OnFinished** actions run — with the matching `isSuccess`.
- The first `GetExecutor` call happens **after** the caster commits the cast (GCD, cost, cooldown,
  **On Activated**). A failed first-stage `BREAK` therefore still costs the full price — see
  [Ability Caster → Casting](Ability-Caster#casting).

> **(!)** Executor conditions are for branching or aborting a cast that is **already paid for**. To stop a
> cast before it costs anything (missing combo point, wrong stance, target not in a state), put the check
> in the ability's **Activation Condition** instead — it is the only condition evaluated before the commit.

---

## Timers

`CAbilityTimer` backs discharge executors and effects. It handles fixed or derived duration/period/count.

| Field | Meaning |
|---|---|
| **Tick Type** | How the three numbers relate — see below. |
| **Duration (ms)** | Total length. `<= 0` = infinite. |
| **Tick Period (ms)** | Time between ticks. |
| **Tick Count** | Number of ticks. |

| Tick Type | Loaded | Computed |
|---|---|---|
| `None` | duration | — (no ticks; it is just a timer) |
| `DynamicDuration` | period, count | `duration = count × period` (at least 1 ms) |
| `DynamicCount` | duration, period | `count = duration / period`, rounded down; `-1` (unknown) for an infinite duration |
| `DynamicPeriod` | duration, count | `period = duration / count` |

A ticking timer (any type but `None`) whose tick period, or tick count (`DynamicCount` aside), ends up
`0` or less is a config error, logged once per ability / effect and field. A timer with no positive tick
period never ticks.

`Timer.TimerEV` (`CAbilityTimerEV`) is the same timer with **Duration / Tick Period / Tick Count**
supplied as [ability variables](Values-And-Variables), evaluated against the cast at `InitTimer` time —
so a channel can last longer with more spell haste.

API of note: `Start()`, `Stop()`, `Update()`, `AddDuration(long delta)` (no-op on infinite timers; tracked
apart from the configured duration, and `Duration` includes it),
`RefreshTimer(cast)` (recompute derived values, drop `AddDuration` time and restart start/end time; the tick schedule is kept),
`ResetTickPhase()` (restart the tick schedule from now), events `OnTick` and `OnExpired`.

---

## See also

- [Ability Caster](Ability-Caster)
- [Actions](Actions)
- [Effects](Effects) — effects use the same timers
- [Node Reference](Node-Reference) — `Executor.*`, `Timer.*`
