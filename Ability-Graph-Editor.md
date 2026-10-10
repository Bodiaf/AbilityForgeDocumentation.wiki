# Ability Graph Editor

`Window > AbilityForge > Ability Library Editor`

One window: a tree of the abilities and effects in a library on the left, a node graph for the selected
one on the right.

---

## Binding it to a library

The **Config** dropdown at the top lists every `.afconfig` in the project. Selecting one resolves:

- which `.aflibrary` is edited (`ability_library_path`);
- which project schemas are cascaded on top of the built-in one (`ability_graph_schema_paths`);
- which enum values the dropdowns offer (`enum_bindings` + `enum_aliases`).

With **`<empty>`** selected there is no library file to write to, so the create menu is disabled.

The chosen config survives domain reloads and editor restarts; everything else is re-derived from the file
each time. The one exception is unsaved work across a domain reload (see [the toolbar](#the-toolbar)).

---

## The list panel

| Control | What it does |
|---|---|
| **Abilities** / **Effects** tabs | Switch which array you are browsing. |
| `+` | Create a new item of a base type, or a **Group**. |
| Search field | Filter by name or id. |
| Click | Open the item in the graph (on release). With unsaved edits you are asked to **Save**, **Discard** or **Cancel** first. |
| `F2` / RMB → *Rename Group* | Rename a group. |
| RMB on an item | **Delete** (confirmed first). The library is saved right away when the deleted item is the open one or the open graph has no unsaved edits; otherwise the deletion waits for your next save. |
| RMB on a folder | **New Group**, **Rename Group**, **Delete Group**. |
| Drag & drop | Move items between groups. Drag an effect onto the graph canvas to drop an **Effect Link** to it, or onto an existing effect link to retarget it. |

**Groups** are an editor-side organisation layer only. They are stored in the layout file next to the
library, not in the library itself — the runtime never sees them.

The layout file is named `{library}.layout.json~` and holds node positions, groups and annotations.
The trailing `~` hides it from Unity: it gets no `.meta`, does not show in the Project window, and is
never included in a player build, even though it sits next to the library under `Resources/`. Moving,
renaming or deleting the library in the Project window moves, renames or deletes its layout file too.

If a visible `{library}.layout.json` (no `~`) sits next to the library, the editor reads and saves that
file instead. The demo libraries ship this way, because hidden files are left out of an exported
`.unitypackage`. A visible layout file is an ordinary asset: it is included in builds when it is under
`Resources/`, and you move or rename it yourself together with the library.

## The toolbar

| Button | What it does |
|---|---|
| **Save** (`Ctrl+S`) | Validates, then writes the library and the layout file. |
| **Validate** | Runs validation without saving. |
| **↺ / ↻** | Undo (`Ctrl+Z`) / Redo (`Ctrl+Shift+Z` or `Ctrl+Y`). |
| **Config** dropdown + refresh icon | Pick the config; the icon rescans the project for `.afconfig` files. |
| **Reload** | Re-reads the config, schemas and library from disk, offering to save first if dirty. |

An unsaved window shows `Ability Library *` in its title, and closing the tab or quitting Unity asks
whether to save.

If the library file exists but cannot be parsed, the window opens it empty with saving disabled and asks
what to do: **Keep File** leaves saving off so you can repair the file by hand; **Start Empty** lets you
author on top of it, and the first save writes a backup copy of the unreadable file next to it before
replacing it.

A script recompile or entering Play Mode keeps the open tab, the open item with its pan and zoom, and any
unsaved edits. Unlinked
nodes on the canvas are kept too. The status bar then shows *Restored unsaved changes*, and the window stays
dirty until you save. Undo history starts fresh from the restored state. The edits are held for the current
editor session only: quitting Unity still asks you to save them.

> `Ctrl+Z` is a reserved editor shortcut that Unity only routes into a UI Toolkit panel when a
> command-handling element has focus. If undo seems dead, click the graph canvas once.

---

## The graph

Each ability or effect opens as a tree of nodes rooted at its **Ability** or **Effect** node.

### Navigation

| Input | Action |
|---|---|
| Middle-drag / Alt-drag | Pan |
| Scroll | Zoom |
| Left-drag on empty space | Rectangle select |
| RMB on empty space | **Create** menu |
| `Ctrl+C` / `Ctrl+V` | Copy / paste (paste lands at the cursor) |
| `Ctrl+D` | Duplicate (nudged next to the original) |
| `Delete` | Delete selection |
| Drag a link from a port into empty space | Menu of the nodes that fit that port; the picked one is created and connected (an effect port opens the effect picker) |

### The Create menu

RMB → **Create** lists every category that has at least one concrete node, in schema declaration order,
with each node under its category (and its `group`, when it declares one). Abstract categories
(`abstract: true`) and root categories (`root: true` — Ability and Effect, which are created from the
library list) are left out.

Also under **Create**:

- **Annotation / Group Box** — a resizable coloured frame for organising the canvas.
- **Annotation / Comment** — a free text note.
- **Effect Ref / Effect Link** — an empty ghost node; double-click it to pick the effect.

Annotations are stored in the layout file, not the library.

### Ports and links

A node's schema fields become either **inline controls** (a text box, a dropdown, a toggle) or **ports**:

| Field kind | Port |
|---|---|
| `nested` | one child of the declared category |
| `actionList`, `conditionList`, `variableList`, `modifierList`, `effectActionList`, `costList`, `nodeList` | an ordered list of children (`nodeList`: of the field's declared category) |
| `effectRef` | a **ghost node** referencing an effect by id |
| `abilityVariable` | a text box **plus** a Value input port — connecting a node overrides the string |

List ports keep their order; the index shown on each connected node is its position in the list.

### Ghost nodes

An `effectRef` field draws a compact read-only node: icon plus `[id] name`. It stores only the effect id.
Double-click it (or RMB → **Pick Effect…**) to choose the effect from a searchable list; RMB → **Open
Effect** opens the referenced effect in the graph.

### Global values

Any **Value** node inside an ability or effect (except `Value.Ref` itself) can be marked **Global** with
the toggle in its header. It
then gets a **Value ID** row, and the serializer stores it under the root's `globalValues` object instead
of inline.

Global values are what `@{id}` resolves — in other Value fields via `${...}`, in `Value.Ref` nodes, and in
descriptions. See [Values & Variables](Values-And-Variables#global-values).

### The `[?]` buttons

A schema field can declare a `help` topic id, which draws a small `[?]` button next to it opening a
reference panel. The built-in one is on **Description** and documents the whole token syntax — the same
content as [Descriptions & Localization](Descriptions-And-Localization#token-syntax).

Topic text lives in `Editor/AbilityGraph/help.json`; edits are picked up on the next click, no recompile.

---

## Validation

**Validate**, and every **Save**, checks the whole document:

- duplicate ability ids and duplicate effect ids;
- icons that do not resolve under `Resources/`;
- `effectRef` fields, in abilities and in effects, pointing at effects that do not exist;
- ability-variable strings (`@{}` / `&{}` / `${}`) that do not parse, and `@{id}` references in them with
  no matching global value;
- `Value.Ref` nodes with an empty or unknown **Value ID**;
- node `type`s that no C# class implements, e.g. a project schema node whose class was renamed or
  never written. Each type is looked up in the same `[CAbilityComponent]` registry the runtime factory
  uses, under the base class its slot loads as.

Errors are listed in a dialog. On save you can still choose **Save Anyway**.

---

## What gets written

| File | Contents |
|---|---|
| `*.aflibrary` | The abilities and effects — the only file the game loads. |
| `{library}.layout.json~` (next to it; or a visible `{library}.layout.json` when one exists) | Node positions, groups, annotations. Editor-only. |

Deleting the layout file loses your canvas arrangement but nothing else.

---

## The Schema Editor

`Window > AbilityForge > Ability Schema Editor`

Edits the `nodes` block of a `.afschema` file: a filtered node list on the left, the selected node's full
property set on the right. It binds to whichever `.afschema` is selected in the Project window, and edits
stay in memory until **Save** (`Ctrl+S`) writes the file. **Reload** drops them and re-reads the file.

See [Schema Reference](Schema-Reference) for the format and for how to add your own nodes.

---

## Typical authoring loop

1. Select the config, pick the **Abilities** tab, press `+` → **Ability**.
2. Fill the root node: **ID**, **Internal Name**, the **Info** block (display name, description, icon),
   range, cooldown, targeting type and target filter.
3. RMB → **Create** → **Executor** → the stage you want; wire it into the root's **Executor** port.
4. RMB → **Create** → **Action** → ...; wire actions into the executor's action list ports.
5. Add **Value** nodes for anything that should scale, or type `${...}` expressions directly into the
   variable fields.
6. **Validate**, then **Save**.
7. Enter play mode — the runtime reads the same file.

---

## See also

- [Node Reference](Node-Reference)
- [Schema Reference](Schema-Reference)
- [Getting Started](Getting-Started)
