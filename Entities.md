# Entities

An **entity** is a prefab an ability spawns into the world: a projectile, a meteor, a lingering zone, a
summon, a trap. AbilityForge instantiates it, hands it its data and the cast that created it, and then
stays out of the way — how it flies, what it hits and when it dies is your code.

Three pieces:

| Piece | Role |
|---|---|
| `IAbilityEntity` | The component on the prefab. Receives `Init`. |
| `CAbilityEntityConfig` | The authored data for that entity (speed, damage, lifetime, prefab path). |
| `CAbilityEntitySpawner` | Decides **where** and **facing which way** it appears. |

`Action.SpawnEntity` wires them together.

---

## `IAbilityEntity`

```csharp
public interface IAbilityEntity
{
    void Init(CAbilityEntityConfig config, CAbilityCast props);
}
```

`Init` runs immediately after the prefab is instantiated. You get:

- the **config** — cast it to your own subclass to read your fields;
- the **cast props** — the source (so you know who fired it), the targeting (so you know where it is
  going), cast variables, and the ability id.

Keep a **fork** of the cast props: an entity that deals damage on impact needs them to raise the damage
event with the right source. Do not keep `props` itself — that is the spawning cast, which carries on
(retargets, cycles its multitarget, ends) while the entity is still alive. `props.Fork()` is an independent
copy whose original targeting is the target current at spawn time; a multitarget is reduced to its current
target. Run hit actions with the hit subject as a scope:

```csharp
using (_cast.PushScope(new CAbilityTargeting_Subject(subject)))
    CAbilityAction.RunActions(_config.OnHitActions, _cast);
```

```csharp
public class MyProjectile : MonoBehaviour, IAbilityEntity
{
    MyProjectileConfig _config;
    CAbilityCast _cast;
    Vector3 _dir;

    public void Init(CAbilityEntityConfig config, CAbilityCast props)
    {
        _config = (MyProjectileConfig)config;
        _cast   = props.Fork();
        _dir    = transform.forward;
        Destroy(gameObject, _config.Lifetime);
    }

    void Update() => transform.position += _dir * _config.Speed * Time.deltaTime;

    void OnTriggerEnter(Collider other)
    {
        // same collider -> subject mapping (and cache) the area queries use
        IAbilitySubject subject = AbilitySubjectResolver.Resolve(other);
        if (subject == null) return;

        // honour the cast's current filter, so the projectile respects the ability's targeting rules
        CTargetFilter filter = _cast.GetTargetFilter();
        IAbilitySubject caster = _cast.source?.GetCasterEntity();
        if (filter != null && !filter.Match(caster, subject)) return;

        subject.HandleAbilityEvent(new CAbilityActionEvent_ApplyDamage(
            _cast.abilityID, _cast.source, _config.Damage.Get(_cast), _config.DamageType));
        Destroy(gameObject);
    }
}
```

Examples that ship with the asset:

- `Examples/Shared/Scripts/abilities/DBasicProjectileEntity.cs` — straight-flying projectile
- `Examples/Shared/Scripts/abilities/DBasicMortarProjectileEntity.cs` — arcing projectile
- `Examples/Shared/Scripts/abilities/DAbilityFallingObjectEntity.cs` — falling impact with a delay, random start height/angle
- `Examples/DemoRPG/Scripts/DRPGAbilityHaloEntity.cs` — persistent attached zone

---

## `CAbilityEntityConfig`

```csharp
public abstract class CAbilityEntityConfig : ScriptableObject
{
    [SerializeField] protected GameObject _prefab;
    public GameObject Prefab => _prefab;

    public virtual void LoadJson(JObject obj);
    public abstract void CollectRequiredCasterAttributes(HashSet<AFID> outAttrs);
}
```

The base carries only the **prefab path** — a Resources-relative path, loaded with
`Resources.Load<GameObject>()`. Everything else is yours:

```csharp
[CAbilityComponent("MyProjectile")]
public class MyProjectileConfig : CAbilityEntityConfig
{
    [SerializeField] float _speed;
    [SerializeField] float _lifetime;
    [SerializeField] CAbilityVariable _damage;
    [SerializeField] AFID _damageType;

    public float Speed => _speed;
    public float Lifetime => _lifetime;
    public CAbilityVariable Damage => _damage;
    public AFID DamageType => _damageType;

    public override void LoadJson(JObject obj)
    {
        base.LoadJson(obj);                       // reads "prefab"
        _speed      = obj["speed"]?.Value<float>() ?? 0f;
        _lifetime   = obj["lifetime"]?.Value<float>() ?? 5f;
        _damage     = CAbilityVariable.Load(obj["damage"], 0f);
        _damageType = CAbilityLoader.LoadAFID(EAbilityFieldType.DamageType, obj["damageType"]);
    }

    public override void CollectRequiredCasterAttributes(HashSet<AFID> outAttrs)
        => _damage?.CollectRequiredCasterAttributes(outAttrs);
}
```

> **(!)** The built-in schema declares **no concrete** `EntityConfig` nodes — every project's entities are
> different. Add a node under the `EntityConfig` category in your own `.afschema`, inheriting
> `_EntityConfigBase`, with a `discriminator` matching your `[CAbilityComponent]` name. See
> [Schema Reference](Schema-Reference).

> **(!)** Do not forget `CollectRequiredCasterAttributes` — without it, attribute snapshotting will not
> freeze the attributes your entity's damage formula reads, and they will evaluate to 0.

---

## Spawners

`CAbilityEntitySpawner` picks the spawn position; the base handles rotation and instantiation.

### Initial rotation

Shared by all spawners:

| **Initial Rotation** | Meaning |
|---|---|
| `Default` | `Quaternion.identity`. |
| `AimFromCaster` | Look rotation along `source.GetAbilityCreationDirection()`. |
| `AimToTarget` | Look rotation from the resolved spawn position toward the targeted subject (unfiltered), falling back to the targeting's position. When the target sits on the spawn point (self-cast, spawn-at-target) it uses the caster's facing instead. Identity if there is no targeting. |

### `EntitySpawner.Source`

Spawns at `source.GetAbilityCreationPosition()` — the caster's muzzle, hand or staff tip, whatever
`GetHostAbilityCreationPoint` returns. Falls back to `Vector3.zero` when the cast has no source.

The right choice for projectiles fired by a character.

### `EntitySpawner.Position`

Spawns at an anchor plus an offset.

| Field | Meaning |
|---|---|
| **Anchor** | `Target` — the targeted subject (unfiltered), or the targeting's position when it has no subject; `Caster` — the source's entity (default); `Position` — the offset used as raw world coordinates. |
| **Offset X / Y / Z** | For `Caster`/`Target`, transformed into the anchor's local frame (rotation and scale included). For `Position`, world coordinates. Subjects with no `Transform` fall back to a world-space offset. |

Ground-targeted zones (`Target` + zero offset), meteors spawning overhead (`Target` + Y offset),
self-centred nova rings (`Caster`).

---

## `Action.SpawnEntity`

| Field | Meaning |
|---|---|
| **Entity Spawner** | Polymorphic `CAbilityEntitySpawner` — where and facing which way. |
| **Entity Config** | Polymorphic `CAbilityEntityConfig` — your data and the prefab. |

It instantiates the prefab, finds the `IAbilityEntity` on the instance and calls `Init(config, props)`.
A prefab with no `IAbilityEntity` component spawns fine but is never initialised. Nothing spawns when the
config, the spawner or the config's prefab is missing (a prefab path that does not resolve is warned
about at load).

---

## Checklist for a new entity type

1. Write the entity `MonoBehaviour` implementing `IAbilityEntity`; put it on the prefab.
2. Put the prefab under a `Resources/` folder.
3. Write the config class deriving from `CAbilityEntityConfig`, tagged `[CAbilityComponent("Name")]`,
   with `LoadJson` and `CollectRequiredCasterAttributes`.
4. Add an `EntityConfig` node to your project `.afschema`, `inherits: "_EntityConfigBase"`,
   `discriminator: "Name"`, with one field per config value.
5. In the graph, drop `Action.SpawnEntity` and wire your config + a spawner into it.

---

## See also

- [Actions](Actions)
- [Schema Reference](Schema-Reference)
- [Extending AbilityForge](Extending-AbilityForge)
- [Node Reference](Node-Reference) — `Action.SpawnEntity`, `EntitySpawner.*`
