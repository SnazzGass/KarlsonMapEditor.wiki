A `PhysicMaterial` defines the friction and bounciness of a surface, controlling how a collider interacts with other colliders during physics simulations.

**Inherits from:** [Object](./Object)

---

## Instantiation

```lua
local mat = PhysicMaterial.new()
```

---

## Properties

| Property | Type | Access | Description |
|---|---|---|---|
| `bounciness` | `number` | read/write | How bouncy the surface is, between `0` (no bounce) and `1` (full bounce). |
| `dynamicFriction` | `number` | read/write | The friction used when the object is moving, between `0` (no friction) and `1` (full friction). |
| `staticFriction` | `number` | read/write | The friction used when the object is still, between `0` (no friction) and `1` (full friction). |
| `bounceCombine` | `PhysicMaterialCombine` | read/write | How the bounciness of two colliding surfaces is combined. |
| `frictionCombine` | `PhysicMaterialCombine` | read/write | How the friction of two colliding surfaces is combined. |

---

## PhysicMaterialCombine

The `bounceCombine` and `frictionCombine` properties accept values from the `PhysicMaterialCombine` enum:

| Value | Description |
|---|---|
| `PhysicMaterialCombine.Average` | The average of the two values is used. |
| `PhysicMaterialCombine.Minimum` | The smaller of the two values is used. |
| `PhysicMaterialCombine.Maximum` | The larger of the two values is used. |
| `PhysicMaterialCombine.Multiply` | The two values are multiplied together. |

```lua
local mat = PhysicMaterial.new()
mat.bounciness = 0.8
mat.bounceCombine = PhysicMaterialCombine.Maximum

local col = Find("bouncy_cube").GetComponent("Collider")
col.material = mat
```