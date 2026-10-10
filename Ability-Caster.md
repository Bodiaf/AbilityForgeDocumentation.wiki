# Ability Caster

`CAbilityCaster` is a subject's individual source of ability usage. It owns:

- the **spellbook** — the list of `CAbility` instances this entity has learned;
- the **cooldowns** of those abilities, and the **global cooldown**;
- the **single in-flight cast** — its ability, cast props and running executor.

It is a plain `[Serializable]` class, not a component. `CAbilitySubjectCaster` creates, initialises and
ticks one for you; add your own if you need more control.

> **One cast at a time.** A caster refuses a second `UseAbility` while `IsCasting` is true
> (`EAbilityUseResult.AlreadyCasting`). If an entity needs parallel casts — an off-hand weapon, a passive
> channel — give it several `CAbilityCaster` instances.

---

## Setup

```csharp
CAbilityCaster caster = new CAbilityCaster();
caster.Init(this);          // 'this' implements IAbilityCasterHost

void Update() => caster.Update();   // once per frame: cooldowns, GCD, running executor
```

`Init` also subscribes the host's `OnAbilityEvent` to the caster's event stream.

---

## Spellbook

| Method | Description |
|---|---|
| `bool AddNewAbility(uint abilityID)` | Looks the id up in `CAbilityLibrary` and learns it. `false` if not in the library. |
| `bool AddNewAbility(CAbilityInfo info)` | Same, from an info you already have. Creates a fresh `CAbility` instance via `info.CreateAbilityInstance()`. Refuses duplicates. |
| `bool RemoveAbility(uint abilityID)` | Forgets it, drops its cooldown, breaks the current cast if it was casting that ability, and **destroys the instance**. |
| `bool RemoveAbility(CAbilityInfo info)` | Same by info. |
| `CAbility GetKnownAbility(uint abilityID)` | The caster's own instance, or `null`. |
| `void ClearSpellBook()` | Destroys every learned instance and empties the book. Called by `Shutdown`. |

Each caster gets its **own** `CAbility` instance, so per-owner state (its cooldown object) is private.
The action lists inside are still shared with the template — see the warning in
[Architecture Overview](Architecture-Overview).

> **The caster owns its spellbook.** Those instances are runtime `ScriptableObject`s: not scene-bound,
> so they survive their owner's `GameObject` and even a scene load unless something destroys them. The
> caster does that in `RemoveAbility` and `ClearSpellBook` — you only have to make sure `Shutdown` runs.
> See [Teardown](#teardown).

---

## Availability checks

| Method | Description |
|---|---|
| `EAbilityUseResult IsAbilityAvailable(uint abilityID)` | Cheap check: is the spellbook initialised, and is the ability in it? |
| `EAbilityUseResult CanUseAbility(CAbility, CAbilitySource, IAbilityTargeting)` | The full pre-cast gate. Returns `Ok`, or the **first** failing reason. |
| `bool IsAbilityOnCooldown(uint abilityID)` | Is a cooldown currently blocking it? |
| `int GetAbilityCooldownTime(uint abilityID)` | Milliseconds left, `0` if none. |
| `CAbilityCooldown GetAbilityCooldown(uint abilityID)` | The cooldown object itself (charges, period, ...). |
| `int GetGCD()` | Milliseconds left on the global cooldown. |
| `AFID GetAbilityTargetType(uint abilityID)` | The targeting subtype the ability expects — build a matching targeting before casting. |

`CanUseAbility` checks, in order:

1. **targeting subtype** matches the ability's declared type → `MismatchTargetingType`
2. for subject targeting, the target **resolves through the ability's base filter** → `WrongTargetTags`
3. **GCD** (only if the ability has *Affect GCD*) → `OnGCD`
4. **cooldown** → `OnCooldown`
5. **cost**, via `host.CheckAbilityCost` → `NotEnoughResource`
6. **range**, if `rangeMin` or `rangeMax` is set → `TargetTooClose` / `TargetTooFar`

---

## Casting

```csharp
EAbilityUseResult UseAbility(uint abilityID, IAbilityTargeting targeting = null)
```

The main entry point. What it does, in order:

1. refuse if already casting;
2. `IsAbilityAvailable`, then `CanUseAbility` with a fresh `CAbilitySource_Caster`;
3. build the `CAbilityCast` — snapshot caster attributes if enabled, set the ability id and globals
   container, with the target as its original targeting and the ability's target filter as its original
   filter;
4. evaluate the ability's **activation condition** → `ConditionsNotMet`;
5. ask the host `CanStartCharging` → `CannotStartCharging`;
6. start the **GCD** if the ability affects it;
7. run the ability's **OnActivated** actions, raise `AbilityActivated`;
8. **commit**: pay the cost through `host.BurnAbilityCost` (only if the ability has *Burn Cost On
   Activation*), activate the cooldown, raise `AbilityCommitUse`;
9. get the first executor:
   - chain aborted by a failed condition → finish with `isSuccess = false`, return
     `AbilityFailedActivation`;
   - no executor at all → instant ability, finish with `isSuccess = true`, return `Ok`;
   - otherwise start it and return `Ok`.

Returning `Ok` means the cast **started**, not that it finished.

> **(!)** Executor conditions — including the **first** stage's — are evaluated in step 9, **after** the
> commit. A first-stage condition that fails with `BREAK` returns `AbilityFailedActivation` with the GCD
> running, the cost paid, the cooldown started, and both the **On Activated** and **On Finished** actions
> already run. Use the ability's **Activation Condition** (step 4) for anything that must stop the cast
> before it costs something; use executor conditions to branch or abort a cast that is already paid for.

| Method | Description |
|---|---|
| `bool TryContinueCurrentCast()` | Advances a `Manual` executor early (a second button press). `false` if not casting or the executor does not allow it. |
| `void BreakAbilityUse()` | Cancels the current cast. Runs **OnFinished** actions with `isSuccess = false`. |
| `EAbilityUseResult ApplyEffect(uint effectID, CAbilitySource source = null, EOnEffectExists onExists = Refresh, EEffectRefresh refreshFlags = Timer \| CastProps)` | Applies a library effect straight to this caster (self-target), bypassing the ability flow. Requires the host to be an `IAbilitySubject`. An instance already on the caster goes through the same [on-exists policy](Effects#applying-an-effect) as `Action.EffectApply` (applyer matched by `SameRoot`), so calling it again refreshes the effect instead of stacking a second copy. |

---

## Cast state

| Member | Description |
|---|---|
| `bool IsCasting` | Is a cast in flight? |
| `CAbility GetCurrentCastAbility()` | The ability being cast, or `null`. |
| `CAbilityExecutor GetCurrentExecutor()` | The running executor stage — cast it to `CAbilityExecutor_Timer` / `_Discharge` for `GetProgress()`. |

Progress bar:

```csharp
if (caster.GetCurrentExecutor() is CAbilityExecutor_Timer t)
    _castBar.fillAmount = t.GetProgress();
```

---

## Charges and cost passthrough

The caster forwards these to the host, so actions can reach them through the cast's source:

| Method | Description |
|---|---|
| `float GetHostAttributeValue(AFID)` | The host's value for an attribute. |
| `bool BurnHostAbilityCost(uint abilityID)` | Asks the host to pay the ability's costs. Driven by `Action.AbilityBurnCost`; the commit-time payment (*Burn Cost On Activation*) calls the host directly. |
| `bool AddAbilityCharges(uint abilityID, int count)` | Restores charges on a `Charges` cooldown. |
| `bool RemoveAbilityCharges(uint abilityID, int count)` | Consumes charges. |
| `Vector3 GetHostAbilityCreationPoint()` / `...Direction()` | Where projectiles and areas originate. |

Charge methods are no-ops on abilities whose cooldown is not `Cooldown.Charges`. They work on any known
ability, cast or not — draining an ability's charges before its first use blocks it exactly as spending
them would.

---

## Cooldowns

The cooldown **object** belongs to the caster's own `CAbility` instance — that is the single source of
truth, and `GetAbilityCooldown` hands it to you directly. The caster keeps an `abilityID →
CAbilityCooldown` map on the side purely as an **update list**: what still needs ticking this frame. An
ability is never "not on cooldown" because it is missing from that map — `IsAbilityOnCooldown` always
asks the cooldown's own `Check()`.

An entry stays in the update list while the cooldown reports `IsIdle() == false` — a timer still
running, charges below max, or a use delay still counting down — and is dropped the frame it goes idle,
which is when `AbilityCooldownEnd` fires.

| Type | Behaviour |
|---|---|
| `Cooldown.Timer` (`CAbilityCooldown_Timer`) | Blocks the ability for `period` ms after use. |
| `Cooldown.Charges` (`CAbilityCooldown_Charges`) | N charges refilled over time, with an optional lockout between consecutive uses. |

`Charges` parameters:

| Parameter | Meaning |
|---|---|
| **Activation Behaviour** | `ContinueCooldown` — keep the running refill on use. `InterruptCooldown` — stop it. |
| **Cooldown Type** | `StartOnActivate` — refill timer starts on first use. `StartOnDepleted` — starts when the last charge is spent. `Manual` — no timed refill at all. |
| **Restore Type** | `OneByOne` — one period restores one charge. `AllAtOnce` — one period restores all. |
| **Max Charges** | Charge cap. |
| **Charge Cooldown (ms)** | One refill period. |
| **Charge Use Delay (ms)** | Lockout between consecutive uses; ticks down regardless of the refill state. |

`Check()` for charges is "has at least one charge **and** the use delay has elapsed" — the refill state
itself does not block. `Manual` has no timed refill at all, so charges come back only through
`AddAbilityCharges` / `Action.AbilityAddCharges`, and the ability is blocked at zero charges until they
do.

---

## Caster events

Subscribe to observe the cast without polling:

```csharp
caster.OnAbilityEvent += (c, evt) => { /* ... */ };
```

`CAbilitySubjectCaster` already routes these into `IAbilityCasterHost.OnAbilityEvent`.

| Event | Raised when | Extra data |
|---|---|---|
| `CAbilityCasterEvent_AbilityActivated` | The ability activated: raised right after its **OnActivated** actions, before the commit. | |
| `CAbilityCasterEvent_AbilityCommitUse` | Cost (if *Burn Cost On Activation*) and cooldown committed — the point of no return. | |
| `CAbilityCasterEvent_AbilityExecutorStarted` | An executor stage began. | `Executor` |
| `CAbilityCasterEvent_AbilityExecutorFinished` | An executor stage ended. | `Executor`, `IsSuccess` |
| `CAbilityCasterEvent_AbilityFinished` | The whole cast ended. | `IsSuccess` |
| `CAbilityCasterEvent_AbilityCooldownEnd` | An ability's cooldown expired. | |
| `CAbilityCasterEvent_GCDEnd` | The global cooldown expired. | |

All derive from `CAbilityCasterEvent`, which carries `Caster` and `Ability`.

Typical use: cast bars on `ExecutorStarted`/`ExecutorFinished`, animation triggers on `Activated`,
hotbar desaturation on `CommitUse` and `CooldownEnd`.

---

## Update

```csharp
public void Update()
```

Once per frame, in this order:

1. ticks every live cooldown; when one goes idle it is dropped from the update list,
   `ability.OnAbilityCooldownEnd()` is called and `AbilityCooldownEnd` is raised;
2. ticks the GCD, raising `GCDEnd` when it hits zero;
3. ticks the running executor.

Time comes from `AbilityTime` (`Time.timeAsDouble` in milliseconds), so everything respects `Time.timeScale`.

---

## Teardown

```csharp
public void Shutdown(bool fireFinishActions = true, bool keepSpellBook = false)
```

**Whoever creates a caster owns its teardown.** `CAbilitySubjectCaster` already does this for you; if you
hold your own `CAbilityCaster`, call `Shutdown` from `OnDestroy`:

```csharp
void OnDestroy()
{
    _caster.Shutdown(!AbilityLifecycle.IsTearingDown(gameObject));
}
```

`Shutdown` ends the in-flight cast, destroys the spellbook, clears the cooldowns and the GCD, and
detaches every `OnAbilityEvent` listener.

| Parameter | Effect |
|---|---|
| `fireFinishActions: true` (default) | Breaks the cast through the normal path, so the ability's `OnFinished` actions run and `AbilityFinished` reaches its listeners. |
| `fireFinishActions: false` | Drops the cast silently. Pass this when the whole scene is going away — `AbilityLifecycle.IsTearingDown(gameObject)` answers that question. |
| `keepSpellBook: false` (default) | Destroys every learned `CAbility`. |
| `keepSpellBook: true` | Keeps them alive for a pooled caster you will `Init` again. That caster now owns them: call `ClearSpellBook()` when it is finally destroyed. |

Skipping `Shutdown` leaks: a cast left in flight never fires its `OnFinished` actions and every
`AbilityFinished` listener waits forever, and every learned `CAbility` instance stays alive — one
`ScriptableObject` per ability per caster, which adds up fast on a spawn/despawn loop.

> **After `Shutdown` the caster is reusable, but empty.** Another `Init` works, but the spellbook is gone
> (unless you passed `keepSpellBook: true`) and so is the cooldown state that lived on those instances —
> re-learn the abilities. `Init` also re-subscribes only the **host's** `OnAbilityEvent` handler, so UI,
> VFX and network listeners have to re-subscribe themselves after every `Init`.

---

## `IAbilityCasterHost`

The game-side bridge the caster talks to. Implement it, or derive from `CAbilitySubjectCaster` which
already does. See [Ability Subjects](Ability-Subjects#iabilitycasterhost-implementation) for the
member-by-member table.

---

## See also

- [Executors](Executors)
- [Abilities & Library](Abilities-And-Library)
- [Targeting](Targeting)
- [Enums & Result Codes](Enums-And-Result-Codes) — the full `EAbilityUseResult` list
