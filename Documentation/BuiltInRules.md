Package entry point: [README](../README.md)

---

<h1><img src="images/Icon.png" alt="Logo" width="80" align="middle" />&nbsp; Scene Validation - Built-in Rules</h1>

This page lists optional built-in `ValidationRule` checks shipped with this package. 

In case you do not want to apply these you can opt-out via the [Project Settings - Rules](ProjectSettings.md#rules) or [Project Settings - Pre-Filters](ProjectSettings.md#pre-filters).

## Contents

- [Special Rules](#special-rules)
- [Version Control](#version-control)
- [Core Components](#core-components)
- [Input System (if installed)](#input-system-if-installed)
- [TextMeshPro (if installed)](#textmeshpro-if-installed)
- [UGUI (if installed)](#ugui-if-installed)

---

## Special Rules

These are a bit outliers in the general rule system and have to be configured individually via [Project Settings - Rules](ProjectSettings.md#rules)

- `UnityEvent` (and its variants) persistent listeners are checked for
  - target objects may not be unassigned
  - target method needs to exist
- `GameObject` is checked for **Missing Components**
- `Component` and `ScriptableObject` are checked for missing **Managed-Reference Types** (`[SerializeReference]`)
- `ScriptableObject` assets are checked for unloadable entries caused by **Missing Scripts**
- [experimental - off by default] `GameObject` is checked for **Broken Prefab References**

## Version Control

Assembly: `derHugo.SceneValidation.Rules.VersionControl`

Find these toggles under **Project Settings > derHugo > SceneValidation > Rules > Project Rules**.
The rules use the Project scope. Explicit refresh checks all enabled rules. The two Unity settings rules also run automatically when their setting changes.

| Rule | Default | Run mode | Action |
| --- | --- | --- | --- |
| Meta files are visible | On | Automatic | Sets the version control mode to Visible Meta Files if it is Hidden Meta Files. |
| Assets use text serialization | On | Automatic | Sets asset serialization to Force Text. |
| Git merges Unity YAML files with UnityYAMLMerge | Off | Manual only | Opens `.gitattributes` for manual editing. |

The Smart Merge rule applies only in Git repositories. It looks for `merge=unityyamlmerge`
on the `*.unity`, `*.prefab`, and `*.asset` patterns, directly or through an attribute macro.
It checks the attributes file. Configure the merge driver separately in Git.

## Core Components

Assembly: `derHugo.SceneValidation.Rules.Core`

| Type            | Rules                                                                       |
|-----------------|-----------------------------------------------------------------------------|
| `AudioListener` | at most one per scene (error when several are enabled, otherwise a warning) |
| `Animator` | warns when a curve in a controller clip targets a missing path below the Animator |
| `MeshCollider`  | `m_Mesh` required                                                           |
| `MeshFilter`    | `m_Mesh` required; `MeshRenderer` component required                        |
| `MeshRenderer`  | `MeshFilter` component required                                             |
| `RectTransform` | `rect` dimensions may not be negative                                       |
| `Renderer`      | `sharedMaterials` may not be empty; `sharedMaterials` items may not be null |
| `Rigidbody`     | requires at least one `Collider`                                            |
| `Rigidbody2D`   | requires at least one `Collider2D`                                          |

The Animator rule checks float and object reference curves in the clips of the
assigned controller, including effective override clips. It reports each missing
path once per clip. With automatic scanning enabled, curve edits refresh the
Animators that use that clip and refresh dependent prefab and scene results.
Saving or reimporting a clip also queues a refresh. Empty paths refer to the Animator root. The rule skips an
Animator if its optimized rig does not expose the full hierarchy.

## Input System (if installed)

Assembly: `derHugo.SceneValidation.Rules.InputSystem`

| Type                       | Rules                    |
|----------------------------|--------------------------|
| `InputSystemUIInputModule` | `m_ActionsAsset` required |

## TextMeshPro (if installed)

Assembly: `derHugo.SceneValidation.Rules.TextMeshPro`

| Type       | Rules                                               |
|------------|-----------------------------------------------------|
| `TMP_Text` | `m_fontAsset` required; `m_sharedMaterial` required |

## UGUI (if installed)

Assembly: `derHugo.SceneValidation.Rules.UGUI`

| Type         | Rules                                                                   |
|--------------|-------------------------------------------------------------------------|
| `Selectable` | `targetGraphic` required if `transition` is `ColorTint` or `SpriteSwap` |
