Global methods are available anywhere in your script without any imports or setup.

---

#### `Find(name)`
Finds an active game object in the scene by name.

| Parameter | Type     | Description                          |
| --------- | -------- | ------------------------------------ |
| `name`    | `string` | The name of the game object to find. |

**Returns:** `GameObject` — the game object with the given name, or `nil` if not found.

```lua
local cube = Find("cube_1")
```

---

#### `FindAll(name)`
Finds all active game objects in the scene that have the specified name.

| Parameter | Type     | Description                           |
| --------- | -------- | ------------------------------------- |
| `name`    | `string` | The name of the game objects to find. |

**Returns:** `Table` — A table of the game object with the given name.

```lua
local cube_table = FindAll("cube")
for _, cube in cube_table do
    cube.transform.position += Vector3.up
end
```

---

#### `Destroy(obj)`
Destroys the given object.

| Parameter | Type     | Description            |
| --------- | -------- | ---------------------- |
| `obj`     | `Object` | The object to destroy. |

```lua
Destroy(Find("cube_1"))
```
> **Note:** The object is still truthy after it is destroyed. You can check if the object still exists by checking if the object is equal to `nil`.

---

#### `Instantiate(obj)`
Clones the given object and returns the clone.

| Parameter | Type     | Description          |
| --------- | -------- | -------------------- |
| `obj`     | `Object` | The object to clone. |

**Returns:** `Object` — the cloned object.

```lua
local cube = Find("cube_1")
local clone = Instantiate(cube)
clone.name = "cube_2"
```

---

#### `IsPlayer(go)`
Returns `true` if the given game object is a player. Equivalent to `go.GetComponent("PlayerMovement") ~= nil`.

| Parameter | Type         | Description               |
| --------- | ------------ | ------------------------- |
| `go`      | `GameObject` | The game object to check. |

**Returns:** `boolean` — `true` if the game object is a player, `false` otherwise.

```lua
local trigger = Find("trigger_obj").GetComponent("Trigger")
trigger.Enter = function(go)
    if IsPlayer(go) then
        print("A player entered the trigger")
    end
end
```

---

#### `Raycast(origin, direction, maxDistance, layerMask)`
Casts a ray through the scene and returns information about the first object hit.

| Parameter     | Type      | Description                                                                                                                                                                        |
| ------------- | --------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `origin`      | `Vector3` | The origin point of the ray in world space.                                                                                                                                        |
| `direction`   | `Vector3` | The direction of the ray.                                                                                                                                                          |
| `maxDistance` | `number`  | The maximum distance of the ray. Defaults to infinity if not provided.                                                                                                             |
| `layerMask`   | `number`  | A bit mask specifying which layers to test against. Defaults to a mask of Default, Player, Ground, Object, Enemy, Gun, and Glass Layers. See: [Layers](./Layers) |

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
obj = Find("my_obj")
local hit = Raycast(obj.position, Vector3.up, 10, Layer.Player)
if hit then
    print("A player is above the obj")
end
```

---

#### `CreateExplosion(position)`
Creates an explosion at the given position. The explosion applies a strong knockback force to nearby objects and creates particle effects, but does not damage players.

| Parameter  | Type      | Description                                             |
| ---------- | --------- | ------------------------------------------------------- |
| `position` | `Vector3` | The position in world space to create the explosion at. |

```lua
CreateExplosion(Vector3.new(0, 10, 0))
```

---

#### `BakeReflections()`
Updates the scene's reflection probe. Call this after making changes to the skybox or the Sun light to ensure reflections are up to date.

```lua
BakeReflections()
```