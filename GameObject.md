The `GameObject` is the fundamental object type in Unity. Every object in the scene is a GameObject.

**Inherits from:** [Object](./Object)

---

## Accessing GameObject

Use the global `Find` function to get a game object by name, or create one from scratch using the static method `new`

```lua
local primordial_obj = Find("primordial")
local empty_obj = GameObject.new()
```

---

## Properties

| Property            | Type        | Access     | Description                                                                                                |
| ------------------- | ----------- | ---------- | ---------------------------------------------------------------------------------------------------------- |
| `activeSelf`        | `boolean`   | read only  | Whether the game object is active in itself, regardless of its parents.                                    |
| `activeInHierarchy` | `boolean`   | read only  | Whether the game object is active in the scene, taking its parents into account.                           |
| `layer`             | `number`    | read/write | The layer the game object belongs to. This is a value between 0 and 31. See [Layers](./Layers).            |
| `transform`         | `Transform` | read only  | The Transform component attached to this game object.                                                      |
| `material`          | `Material`  | read/write | The material on this game object's MeshRenderer. Only works on objects that have a MeshRenderer component. |

> **Note:** `material` will throw an error if the game object does not have a MeshRenderer component.

---

## Methods

#### `SetActive(value)`
Activates or deactivates the game object.

| Parameter | Type      | Description                                |
| --------- | --------- | ------------------------------------------ |
| `value`   | `boolean` | `true` to activate, `false` to deactivate. |

```lua
Find("cube_1").SetActive(false)
```

---

#### `GetComponent(type)`
Returns the component with the given name attached to this game object.

| Parameter | Type     | Description                                 |
| --------- | -------- | ------------------------------------------- |
| `type`    | `string` | The name of the component type to retrieve. |

**Returns:** `Component` — the component, or `nil` if not found.

```lua
local rb = Players[1].GetComponent("Rigidbody")
```

---

#### `AddComponent(type)`
Adds a component of the given type to this game object and returns it.

| Parameter | Type     | Description                                                                                    |
| --------- | -------- | ---------------------------------------------------------------------------------------------- |
| `type`    | `string` | The namespace, the fully qualified name of the component to add, and the name of the assembly. |

**Returns:** `Component` — the newly added component.

```lua
local rb = Find("cube_1").AddComponent("KarlsonMapEditor.Scripting_API.Trigger, KarlsonMapEditor")
```

---

#### `GetComponentInChildren(type)`
Returns the component of the given type on this game object or any of its children.

| Parameter | Type     | Description                                                                                         |
| --------- | -------- | --------------------------------------------------------------------------------------------------- |
| `type`    | `string` | The namespace, the fully qualified name of the component to retrieve, and the name of the assembly. |

**Returns:** `Component` — the component, or `nil` if not found.

```lua
local rb = Find("car").GetComponentInChildren("UnityEngine.Rigidbody, UnityEngine")
```

---

#### `GetComponentInParent(type)`
Returns the component of the given type on this game object or any of its parents.

| Parameter | Type     | Description                                                                                         |
| --------- | -------- | --------------------------------------------------------------------------------------------------- |
| `type`    | `string` | The namespace, the fully qualified name of the component to retrieve, and the name of the assembly. |

**Returns:** `Component` — the component, or `nil` if not found.

```lua
local rb = Find("wheel").GetComponentInParent("UnityEngine.Rigidbody, UnityEngine")
```

---

> **Note:** `GetComponent` uses Unity's built-in string lookup and accepts simple names like `"Rigidbody"`. This is not available for `AddComponent`, `GetComponentInChildren` and `GetComponentInParent`. Instead they are implemented with [System.Type.GetType](https://learn.microsoft.com/en-us/dotNet/api/system.type.gettype?view=net-10.0#system-type-gettype(system-string)) which requires the namespaced fully qualified type names as well as the assembly name the type is from.