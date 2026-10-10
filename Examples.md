# Examples

Three playable demos ship with AbilityForge, plus a shared asset folder. They are the fastest way to see a
working integration — every extension point below is exercised somewhere in them.

Everything under `Examples/` is safe to delete once you no longer need it.

> **(!)** **Remove `Examples/` before you build and ship your game.** The demos keep their libraries,
> icons, prefabs and models under `Resources/` folders, and Unity puts everything under a `Resources/`
> folder into every player build, whether a scene uses it or not. Keeping the folder adds the demo
> content to your build size. The demo files carry `d3p_`, `da_`, `drpg_` and `demo_` prefixes so
> their `Resources.Load` paths do not collide with yours while they are in the project.

---

## Demo RPG

`Examples/DemoRPG/Scenes/ExampleDemoRPG.unity`

Top-down, mouse-and-keyboard, click-to-target. A spellbook of 13 abilities and 9 effects across three
swappable classes, plus friendly and enemy dummies.

Abilities: Fireball, Healing Touch, Combustion, Damage Amp, Environment Ignition, Arcane Beam,
Arcane Barrage, Ice Comet, Renew, Chain Heal, Healing Burst, Holy Halo, Beacon of Light.

What it demonstrates:

| Feature | Where |
|---|---|
| `CAbilitySubjectCaster` player with resources and attributes | `Scripts/CPlayer.cs` |
| Swappable class loadouts | `Scripts/CPlayerClass.cs`, `GUIClassChanger.cs` |
| Subject with faction data | `Scripts/DRPGAbilitySubject.cs` |
| Overriding a built-in action | `Scripts/DRPGActionApplyDamage.cs` — extends `CActionApplyDamage` with global and per-school damage amplifiers |
| Spawned entities | `Shared/Scripts/abilities/DAbilityFallingObjectEntity.cs` (falling impact), `DRPGAbilityHaloEntity.cs` (attached persistent zone) + its config |
| Chain targeting, area collection, sorting | the Chain Heal and Arcane Barrage graphs |
| Aura effects | Holy Halo, Beacon of Light |
| Environment source | `DRPGEnvironmentIgnition.cs`, `Shared/Scripts/environment/DEnvironmentEmitter.cs` |
| UI | `GUIPlayerAbilityBar.cs`, `CTargetMarker.cs`, `CPlayerClassSlotUI.cs` |

---

## Demo 3P

`Examples/Demo3P/Scenes/ExampleDemo3P.unity`

Third-person action shooter. 9 abilities and 5 effects, driven by held triggers and toggles rather than a
hotbar.

Abilities: Minigun, Lazor, Flamethrower, Mortar, Rocket Launcher, Bombardment, Dummy Blaster, Jetpack
Toggle, Dodge.

What it demonstrates:

| Feature | Where |
|---|---|
| `CAbilitySubject` with a **manually driven** caster | `Scripts/player/CPlayer3P.cs` |
| A whole custom node family from a project schema | `Scripts/ability_system/D3PActionAnimation.cs`, `D3PAbilityAnimationActions.cs` + `d3p_schema.afschema` |
| A custom executor | `Scripts/ability_system/D3PDischargeWithCounter.cs` — a discharge that counts its ticks into a cast variable |
| Custom entity spawner | `Scripts/ability_system/D3PMinigunProjectileSpawner.cs` — a source spawner with spread growing per discharge tick |
| AI dummies with abilities | `Scripts/dummy/D3PDummyBrain.cs`, `D3PDummyBehaviour*.cs` |
| Resource-driven toggles | `S3PPlayerResource.cs`, `CPlayer3PTurboFuelBarUI.cs` |
| HUD | `Scripts/ui/GUIPlayer3PHUD.cs`, `CPlayer3PEffectsUI.cs`, `CPlayer3PHealthBarUI.cs` |

---

## Demo Arena

`Examples/DemoArena/Scenes/ExampleDemoArena.unity`

Benchmark / stress scene. Greens and Reds spawn in opposite zones and push across the arena; six pawn
classes (warrior, archer, mage, priest, paladin, commander) differ only in prefab data, sharing a library of
27 abilities and 8 effects. A panel sets the
count per class, spawns once or keeps refilling the dead, and a stats overlay shows FPS and casts,
damage and heal events per second.

What it demonstrates:

| Feature | Where |
|---|---|
| Data-driven AI on top of `CAbilityCaster.CanUseAbility` — usable set, weighted pick, re-roll on failed conditions, nearest / farthest / random attack target | `Scripts/pawn/DAPawnBrain.cs` |
| `CAbilitySubjectCaster` with one resource, base + modifier attributes, typed damage mitigation, self aura | `Scripts/pawn/DAPawn.cs` |
| Relation-driven ally / enemy targeting with `DemoRelationsResolver` | pawns implement `IDemoFactionSubject` |
| Allocation-free target detection for hundreds of casters (spatial grid, no trigger colliders) | `Scripts/arena/DAPawnRegistry.cs` |
| Subject flags driving AI (Stunned / Rooted / Silenced) | `DAEnums.cs`, `DAPawnBrain.cs` |
| Spawn modes and control panel | `Scripts/arena/DAArenaController.cs`, `Scripts/ui/DAArenaGUI.cs` |

---

## Shared

`Examples/Shared/` — assets and scripts used by all demos.

| File | What it shows |
|---|---|
| `Scripts/DemoRelationsResolver.cs` | **A relation resolver.** A symmetric faction table turning two factions into ally / enemy / neutral. The reference implementation of `IAbilityRelationResolver`. |
| `Scripts/IDemoFactionSubject.cs`, `ExampleEnums.cs` | The demo faction model and enum vocabularies the configs bind. |
| `Scripts/abilities/DBasicProjectileConfig.cs` + `DBasicProjectileEntity.cs` | The canonical entity-config / entity pair. |
| `Scripts/abilities/DBasicMortarProjectileConfig.cs` + `DBasicMortarProjectileEntity.cs` | An arcing projectile that runs its actions once at the landing point. With `_collisionHit` enabled, it detonates early on the first valid target it hits in flight. |
| `Scripts/abilities/DemoEffectConfig.cs` + `DemoEffectEntity.cs` | A spawned entity that carries an effect. |
| `Scripts/vfx/DActionPlayMyVFX.cs`, `DActionStopMyVFX.cs`, `DActionPlayMyChainEffect.cs` | Custom actions driving presentation only. **Play My VFX** also shows a project-defined node family: its `Params` port (`nodeList` of `VFXParam`) collects **VFX Param** nodes (name / type / value) into a `Dictionary<string, AFValue>` handed to `ImprovisedVFX.Play`. `BeamVFX` and `RayParticleVFX` read `width` / `length` from it (`BeamVFX` also `angle` / `attach`); `ParticleVFX` ignores it. |
| `Scripts/environment/DEnvironmentEmitter.cs` | `CAbilitySource_Environment` — an ownerless world trigger. |
| `Scripts/ui/` | Reusable widgets: ability slot, cast progress bar, effect icons, health bars, floating combat text, tooltips. |

---

## Reading a demo's data

Each demo has its own config trio under `Resources/`, and every config also cascades the shared
`Shared/Resources/Abilities/demo_shader_schema.afschema`:

| Demo | Config | Library | Own schema |
|---|---|---|---|
| RPG | `DemoRPG/Resources/Abilities/drpg_abilityforge_core.afconfig` | `drpg_ability_library.aflibrary` | `drpg_ability_graph_scheme.afschema` |
| 3P | `Demo3P/Resources/Abilities/d3p_core.afconfig` | `d3p_library.aflibrary` | `d3p_schema.afschema` |
| Arena | `DemoArena/Resources/Abilities/da_core.afconfig` | `da_library.aflibrary` | `da_schema.afschema` |

Each library ships with a visible `{library}.layout.json` next to it, so the demo graphs open arranged —
see [Ability Graph Editor](Ability-Graph-Editor#the-list-panel).

Open one in `Window > AbilityForge > Ability Library Editor` by picking it in the **Config** dropdown, then
click an ability in the list to see its graph. Reading the demo graphs alongside the
[Node Reference](Node-Reference) is the quickest way to learn the authoring idioms.

---

## Running them

1. Make sure the project meets the demo requirements:
   - `com.unity.nuget.newtonsoft-json` and `com.unity.inputsystem` are installed. Importing from the
     Asset Store installs both; otherwise install them from the Package Manager
     (`Help > AbilityForge > Show Missing Dependencies` opens it on the missing ones).
     The demo assemblies stay switched off until both are present.
   - *Project Settings > Player > Active Input Handling* includes the Input System.
   - The project uses URP. The demo materials are URP Lit / Particles Unlit and render pink under
     the Built-in pipeline or HDRP; the runtime itself works with any pipeline.
   - TMP Essential Resources are imported (Unity prompts for them the first time a demo scene opens).
2. Open one of the demo scenes.
3. Press Play.

Every demo scene has an `AbilityForgeCoreLoader` wired to its config and to
`DemoRelationsResolver`.

---

## See also

- [Getting Started](Getting-Started)
- [Extending AbilityForge](Extending-AbilityForge)
- [Ability Graph Editor](Ability-Graph-Editor)
