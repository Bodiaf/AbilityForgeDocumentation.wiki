# Descriptions & Localization

Getting an ability's name, numbers and tooltip text out of the library and onto the screen.

---

## The three levels

```csharp
CAbilityInfo info = CAbilityLibrary.Instance.FindAbilityByID(abilityID);

Debug.Log(info.DisplayName);                                  // [localized] name
Debug.Log(info.Description);                                  // [localized] raw template
Debug.Log(CAbilityDescriptions.GetAbilityDescription(info));  // [localized] finished text
```

- **`DisplayName` / `Description`** — the authored strings, passed through `CAbilityText` (so a
  localization provider gets a chance to resolve them). `Description` is still a **template**, with
  `@{}` and `#{}` tokens in it.
- **`CAbilityDescriptions.*`** — runs the template through the parser and gives you display-ready text.

`DisplayNameKey` / `DescriptionKey` expose the **authored** values instead — the localization key, when a
provider is set. Use those for editor tooling and export, never for display.

---

## `CAbilityDescriptions`

```csharp
static string GetAbilityDescription(uint abilityID, CAbilitySource caster = null, IAbilitySubject target = null);
static string GetAbilityDescription(CAbilityInfo info, CAbilitySource caster = null, IAbilitySubject target = null);

static string GetEffectDescription(uint effectID, CAbilitySource caster = null, IAbilitySubject target = null);
static string GetEffectDescription(CAbilityEffectInfo info, CAbilitySource caster = null, IAbilitySubject target = null);
static string GetEffectDescription(CAbilityEffect liveEffect);
```

### Basic vs advanced descriptions

| Mode | Call | Values resolve |
|---|---|---|
| **Basic** | no caster, no target | caster-less. Globals evaluate; caster-dependent parts (attributes, HP, resources) read **0**. |
| **Advanced** | pass a caster (and optionally a target) | against the real caster and target, so the tooltip shows what this character would actually do. The target is used as given — no target filter is applied. |

The **Advanced Description** checkbox on the ability/effect's Info block is a **flag for your UI**: it
marks a description that was authored expecting a caster. AbilityForge does not enforce it — basic
rendering of an advanced description still works, it just prints zeros where caster data was expected.
Read `info.AdvancedDescription` and pick the call accordingly:

```csharp
string text = info.AdvancedDescription
    ? CAbilityDescriptions.GetAbilityDescription(info, myCasterSource, currentTarget)
    : CAbilityDescriptions.GetAbilityDescription(info);
```

`GetEffectDescription(CAbilityEffect)` — the overload taking a **live** effect — renders against that
instance's own stored cast props, so a stacking DoT on a specific enemy shows its real current numbers.

> **Performance.** Do not call `GetAbilityDescription` every `Update()`. Formatting runs a regex over the
> template and evaluates every referenced value. For a static (non-advanced) description, cache the result
> once. For an advanced one, re-render only when the tooltip opens or the caster's stats actually change.

---

## Token syntax

Tokens inside **Display Name** and **Description** are replaced when the text is shown. `name` is the
**Value ID** of a Value node marked **Global** on that ability/effect.

### Value tokens — `@{ }`

| Token | Result |
|---|---|
| `@{name}` | Plain number, trailing zeros trimmed (`12.50` → `12.5`). |
| `@.N{name}` | Fixed N decimals. `@.2{dmg}` → `12.50` |
| `@i{name}` | Integer, **floored**. |
| `@I{name}` | Integer, **rounded**. |
| `@%{name}` | Percent: scales the value ×100 (`0.7` → `70`). **No `%` glyph is added** — type it yourself. |
| `@%i{name}`, `@%.N{name}` | The percent flag combines with the int / decimal flags. |
| `@{name:part}` | A named sub-part of a composite value, e.g. `@{spread:max}`. Combines with any flag: `@i{spread:max}`. |

### Time tokens — value is treated as **milliseconds**

No unit suffix is appended — add `s`, `sec` etc. literally after the token.

| Token | Result |
|---|---|
| `@t{name}` | Auto unit: the largest unit whose value is ≥ 1, seconds being the floor. Max 2 decimals. `200` → `0.2`, `120000` → `2`. |
| `@t.N{name}` | Auto unit, max N decimals (trailing zeros trimmed). |
| `@t:U.N{name}` | Fixed unit `U` = `s` \| `m` \| `h` \| `d` \| `w`, max N decimals. `@t:m.1{cooldown}` |

`.N` is optional in both time forms and defaults to 2 decimals: `@t:s{duration}`.

### Cross-references

Prefix the name with `a<id>/` or `e<id>/`. The referenced ability/effect is looked up in
`CAbilityLibrary` and evaluated **caster-less**.

| Token | Result |
|---|---|
| `@{a42/dmg}` | Ability 42's global value `dmg`. |
| `@i{e7/stacks:max}` | Effect 7's global `stacks`, part `max`, floored. |

### Name tokens — `#{ }`

Insert a display name as plain text.

| Token | Result |
|---|---|
| `#{self}` | This ability/effect's own display name. |
| `#{a42}` | Ability 42's display name. |
| `#{e7}` | Effect 7's display name. |

Names inserted this way go through `CAbilityText` too, so a localized template pulls in localized names.

### Behaviour

- **Unknown or unresolvable tokens are left in the text exactly as typed**, so authoring mistakes stay
  visible instead of turning into blanks. A warning is logged once per token per play session — tooltips
  re-render every frame, so the console is not flooded. A missing ability or effect id passed to
  `CAbilityDescriptions` returns an empty string, again with a single warning.
- Everything else passes through untouched — TextMeshPro markup like `<b>...</b>` or
  `<style="d_damage">...</style>` survives.

The graph shows this same reference behind the `[?]` button next to the **Description** field.

### Example

```
Hurls a bolt for @i{damage} @{damage_type_name} damage.
Applies #{e7} for @t:s{duration}s, dealing @i{e7/tick} damage per tick.
Critical strike chance: @%.1{crit}%
```

---

## Custom token sigils

The parser is extensible. Register a resolver for a new sigil and every description gains it:

```csharp
CAbilityDescriptionParser.RegisterResolver('$', (in CAbilityDescriptionParser.DescriptionToken token,
                                                 CAbilityCast cast,
                                                 IAbilityGlobalsContainer globals) =>
{
    // token.Format, token.Name, token.Sub, token.Raw
    return MyGlossary.Lookup(token.Name);   // return null to leave the token untouched
});
```

The token regex is rebuilt whenever the resolver set changes.

Custom resolvers are dropped at the start of every play session (even with *Reload Domain* off), so a
closure holding scene objects never leaks into the next session. Register them from `Awake`, or from a
`[RuntimeInitializeOnLoadMethod]` with a load type later than `SubsystemRegistration`.

---

## Localization

### `IAbilityTextProvider`

```csharp
public interface IAbilityTextProvider
{
    string Get(string key);   // return null (or the input) when unknown
}
```

`CAbilityText` is the single indirection point between authored strings and displayed text. Ability and
effect infos expose their name and description through it, so a description template **and every name it
pulls in via a `#{}` token** are resolved by the same provider.

With no provider set it is a raw passthrough — the system works untouched without localization.

### Example: `com.unity.localization`

```csharp
public class CAbilityLocalizationProvider : MonoBehaviour, AbilityForge.IAbilityTextProvider
{
    [SerializeField] private string _table = "Abilities";   // your string table collection

    void Awake() // or any point between loc-table load and abilities/effects display usage
    {
        AbilityForge.CAbilityText.Provider = this;
    }

    public string Get(string key)
    {
        var entry = LocalizationSettings.StringDatabase.GetTableEntry(_table, key);
        return entry.Entry?.GetLocalizedString();  // null -> CAbilityText falls back to the key
    }
}
```

`CAbilityInfo` / `CAbilityEffectInfo` try to resolve the name and description through the provider; on a
miss, the raw authored value is returned.

### Implementation notes

- **Do not set the "Smart" flag** on localization fields holding ability descriptions — Unity's smart
  strings collide with the `{}` braces in the token syntax.
- **Register your provider before** anything reads ability or effect names and descriptions.
- `CAbilityText.Provider` is **cleared at the start of every play session** (even with *Reload Domain*
  off), so set it again each session — from `Awake`, or a `[RuntimeInitializeOnLoadMethod]` with a load
  type later than `SubsystemRegistration`.
- Nothing breaks if no provider is registered — the raw field value is returned.
- Resolution happens **at the field**, not inside `CAbilityDescriptionParser.Format` — `Format` is also
  called with already-resolved text, and resolving there would look those strings up a second time.

---

## Building a tooltip

```csharp
CAbilityInfo info = CAbilityLibrary.Instance.FindAbilityByID(id);

_icon.sprite = info.Icon;
_name.text   = info.DisplayName;
_body.text   = CAbilityDescriptions.GetAbilityDescription(info, casterSource, currentTarget);
_cost.text   = info.ResourceCostValue > 0 ? info.ResourceCostValue.ToString() : "";
_cooldown.text = FormatMs(info.GetCooldown());
```

For a buff bar, hold the live `CAbilityEffect` from the subject and read
`GetInfo().Icon`, `GetStacksCount()` and `GetEndTime()`; render the description with
`CAbilityDescriptions.GetEffectDescription(effect)`.

See `Examples/Shared/Scripts/ui/` for working widgets — ability slots, cast progress, effect icons,
floating text.

---

## See also

- [Values & Variables](Values-And-Variables) — globals and named parts
- [Abilities & Library](Abilities-And-Library)
- [Effects](Effects)
