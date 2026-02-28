The `Component` class is the base class for everything attached to a `GameObject`. All Unity component interfaces inherit from it.

**Inherits from:** [Object](./Object)

---

## Properties

| Property | Type | Access | Description |
|---|---|---|---|
| `gameObject` | `GameObject` | read only | The game object this component is attached to. |
| `transform` | `Transform` | read only | The Transform component attached to this component's game object. |

---

## Methods

#### `GetComponent(type)`
Returns the component with the given name attached to the same game object as this component.

| Parameter | Type | Description |
|---|---|---|
| `type` | `string` | The name of the component type to retrieve. |

**Returns:** `Component` — the component, or `nil` if not found.

```lua
local rb = Find("cube_1").GetComponent("Rigidbody")
local col = rb.GetComponent("Collider")
```