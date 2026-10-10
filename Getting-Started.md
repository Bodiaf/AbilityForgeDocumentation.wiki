# Getting Started

Minimal steps to get AbilityForge running in your project.

---

## 1. Create the AbilityForge config files

In the Project tab, inside your `Assets/Resources/*` folder, create the following new files via the
`Create` menu:

- `AbilityForge > Core Config` — core AbilityForge file, contains general parameters, enum links and
  references to other AF config files.
- `AbilityForge > Ability Library` — container for your abilities.
- *(optional)* `AbilityForge > Ability Graph Schema` — contains your custom schemas for your own Ability
  Graph nodes.

![Project window Create menu, AbilityForge submenu with Core Config, Ability Library and Ability Graph Schema](images/screen_1.png)

The three created files:

![The three config files created under Assets/Resources/ability_system](images/screen_2.png)

> **(!)** These configs must be placed inside a `Resources/*` path so they are available to both the
> Ability Graph Editor and in-game runtime components.

---

## 2. Fill your Core Config

### 2.1 Basic configuration

- select the created `Core Config` file in the Project tab
- in the Inspector tab set the field **Ability Library** to your created library file
- if you created an `Ability Graph Schema` — add it to the **Ability Graph Schemas** list

![Core Config inspector: Gcd, Physics Mask, Ability Library and Ability Graph Schemas fields](images/screen_3.png)

### 2.2 Advanced configuration

- *(optional, recommended)* if your players/actors/objects have a separate physical layer for
  interactions — select it in the **Physics Mask** field

  ![Physics Mask dropdown with a custom AbilitySystemLayer ticked](images/screen_4.png)

- leave **Area Query Triggers** on `Ignore` unless abilities should hit subjects through their trigger
  colliders (aggro spheres, interaction radii) — with it on, an AoE that touches the trigger hits the subject

- *(optional, recommended)* if you have, or plan to add, data like character attributes, resources for
  ability use, damage types etc. — you can bind them for use in the schema:

  - expand the **Enum Bindings** block
  - tick the checkbox on the needed enum alias
  - press the `...` button and select the matching C# enum, or input its path manually

  ![Enum Bindings block with the enum type picker open, listing the project's enums under Assembly-CSharp](images/screen_5.png)

  Bound rows show the resolved values; press `Save to File` to write them:

  ![Enum Bindings with Attributes, ResourceType and DamageType bound and their values listed](images/screen_6.png)

  See [Enum Bindings](Enum-Bindings) for what a binding changes at runtime.

- *(optional)* if you want to use enums/lists other than the ones built into AbilityForge (in your custom
  Ability Graph nodes):

  - add your alias to **Enum Aliases**
  - add your enum to your schema manually, as an empty object or a predefined list:
    `"enums": { "your_enum_alias": {} }`

  See [Enum Bindings](Enum-Bindings) and [Schema Reference](Schema-Reference).

### 2.3 Save

Press the `Save to File` button to save changes (`Revert` drops them and re-reads the file).

---

## 3. Integrate your players / actors

- to make the AbilityForge system able to interact with your players/actors — inherit them from the
  `IAbilitySubject` interface
- to make your players/actors able to use abilities — additionally inherit them from `IAbilityCasterHost`
  and use `CAbilityCaster` to activate abilities

At this point you can use one of three levels of inheritance:

1. inherit from abstract `CAbilitySubject` — ready-to-use base class; for full potential you need to
   override some virtual methods. `CAbilityCaster` not included.
2. inherit from abstract `CAbilitySubjectCaster` — same as `CAbilitySubject` but with a `CAbilityCaster`
   and basic methods to work with it.
3. inherit from the `IAbilitySubject` interface — define your own logic from scratch, write your own fate.

See [Ability Subjects](Ability-Subjects) for the full method-by-method breakdown.

For examples of usage see:

- `Assets/AbilityForge/Examples/Demo3P/Scripts/player/CPlayer3P.cs` — `CAbilitySubject` with manual caster
  usage
- `Assets/AbilityForge/Examples/Demo3P/Scripts/dummy/D3PDummyBrain.cs` — simple `CAbilitySubject` dummy
- `Assets/AbilityForge/Examples/DemoRPG/Scripts/CPlayer.cs` — simple player with abilities, inherits
  `CAbilitySubjectCaster` and uses its toolkit

---

## 4. Create your `IAbilityRelationResolver`

AbilityForge ships no relation model of its own — ally / enemy / neutral is your game's data. Provide a
resolver so relation-based target filters can answer.

- create a new script inheriting from `IAbilityRelationResolver`, or add this inheritance to an existing one
- define your `HasRelation` method

```csharp
public class MyRelationResolver : MonoBehaviour, AbilityForge.IAbilityRelationResolver
{
    public bool HasRelation(IAbilitySubject caster, IAbilitySubject target, AFID relation)
    {
        // your own team / faction / ownership model answers here
    }
}
```

See [Relations & Target Filters](Relations-And-Target-Filters) for the full description, and
`Examples/Shared/Scripts/DemoRelationsResolver.cs` for a working faction-table implementation.

---

## 5. Set up AbilityForge in your scene

### 5.1 Autoload on scene `Awake()`

- create a new empty object, or select an existing object
- add the component `AbilityForge Core Loader` (**Add Component → AbilityForge**)
- add your relations resolver from step 4 as a component
- place your Core Config into the **Config (.afconfig)** field
- link your resolver into the **Relation Resolver** field

![Ability Forge Core Loader component with Config and Relation Resolver assigned](images/screen_7.png)

### 5.2 Manual load

In your controller class, when you are ready to load abilities, call the following sequence:

```csharp
AbilityForgeCore.SetRelationResolver(your_resolver);        // set relation resolver before config load
AbilityForgeCore.LoadConfig(core_config_path, force_reload); // begin ability library loading sequence
```

For detailed info see [Core & Config](Core-And-Config).

---

## 6. Add your first abilities

- open `Window > AbilityForge > Ability Library Editor`

  ![Window menu, AbilityForge submenu with Ability Library Editor and Ability Schema Editor](images/screen_usage_1.png)

- in the **Config** dropdown select your core config

  ![Config dropdown in the Ability Library window listing the project's core config](images/screen_usage_2.png)

- select the **Abilities** tab, press `+` > `Ability`
- create your own **magic**
- don't forget to save changes

See [Ability Graph Editor](Ability-Graph-Editor) for the editor tour and [Node Reference](Node-Reference)
for what every node does.

---

## 7. Use an ability

```csharp
// 1. teach the caster the ability (once, e.g. on spawn / on level-up)
_abilityCaster.AddNewAbility(abilityID);

// 2. before use, check what kind of target the ability expects
AFID targetType = _abilityCaster.GetAbilityTargetType(abilityID);

// 3. build the matching targeting
IAbilityTargeting targeting = new CAbilityTargeting_Subject(selectedEnemy);

// 4. cast
EAbilityUseResult result = _abilityCaster.UseAbility(abilityID, targeting);
if (result != EAbilityUseResult.Ok)
    Debug.Log($"cannot cast: {result}");
```

The targeting subtype must match the ability's declared **Targeting Type** — otherwise `UseAbility`
returns `MismatchTargetingType` without casting. See [Targeting](Targeting) for the list of built-in
targeting classes and which subtype each one reports. An ability whose Targeting Type is `None` is cast
with no targeting at all: `UseAbility(abilityID)`.

---

## Where to go next

- [Architecture Overview](Architecture-Overview) — the shape of the whole system.
- [Ability Caster](Ability-Caster) — the full cast lifecycle and caster events.
- [Node Reference](Node-Reference) — every node you can place in the graph.
