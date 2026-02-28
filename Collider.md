The `Collider` component defines the physical shape of a game object for use in physics simulations and collision detection.

**Inherits from:** [Component](./Component)

---

## Accessing Collider

```lua
local col = Find("my_obj").GetComponent("Collider")
```

---

## Properties

| Property   | Type             | Access     | Description                                                                                            |
| ---------- | ---------------- | ---------- | ------------------------------------------------------------------------------------------------------ |
| `enabled`  | `boolean`        | read/write | Whether the collider is active. Disabled colliders do not participate in collisions or trigger events. |
| `material` | `PhysicMaterial` | read/write | The physics material assigned to this collider, controlling friction and bounciness.                   |

---

## Methods

#### `ClosestPoint(point)`
Returns the closest point on the collider's surface to the given point in world space.

| Parameter | Type      | Description                                |
| --------- | --------- | ------------------------------------------ |
| `point`   | `Vector3` | The point in world space to check against. |

**Returns:** `Vector3` — the closest point on the collider's surface.

```lua
local col = Find("my_obj").GetComponent("Collider")
local closest = col.ClosestPoint(Vector3.new(10, 0, 0))
```

---

#### `ClosestPointOnBounds(point)`
Returns the closest point on the collider's bounding box to the given point in world space. Less precise than `ClosestPoint` but cheaper to compute.

| Parameter | Type      | Description                                |
| --------- | --------- | ------------------------------------------ |
| `point`   | `Vector3` | The point in world space to check against. |

**Returns:** `Vector3` — the closest point on the bounding box.

```lua
local col = Find("my_obj").GetComponent("Collider")
local closest = col.ClosestPointOnBounds(Vector3.new(10, 0, 0))
```

---

#### `Raycast(origin, direction, maxDistance)`
Casts a ray against this collider only and returns information about the hit. Unlike the global `Raycast`, this method only tests against this specific collider.

| Parameter     | Type      | Description                                                            |
| ------------- | --------- | ---------------------------------------------------------------------- |
| `origin`      | `Vector3` | The origin point of the ray in world space.                            |
| `direction`   | `Vector3` | The direction of the ray.                                              |
| `maxDistance` | `number`  | The maximum distance of the ray. Defaults to infinity if not provided. |

**Returns:** `table` — a table containing hit information, or `nil` if the ray did not hit. The table has the following fields:

| Field          | Type         | Description                                                   |
| -------------- | ------------ | ------------------------------------------------------------- |
| `point`        | `Vector3`    | The point in world space where the ray hit.                   |
| `distance`     | `number`     | The distance from the origin to the hit point.                |
| `normal`       | `Vector3`    | The surface normal at the hit point.                          |
| `collider`     | `Collider`   | The collider that was hit.                                    |
| `rigidbody`    | `Rigidbody`  | The rigidbody attached to the hit collider, or `nil` if none. |
| `gameObject`   | `GameObject` | The game object the hit collider is attached to.              |
| `textureCoord` | `Vector2`    | The texture coordinate at the hit point.                      |

```lua
local col = Find("my_obj").GetComponent("Collider")
local hit = col.Raycast(Vector3.new(0, 10, 0), Vector3.new(0, -1, 0), 20)
if hit then
    print("hit at distance: " .. hit.distance)
end
```