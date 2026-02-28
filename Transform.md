The `Transform` component controls the position, rotation, and scale of a game object in the scene. Every game object has a Transform.

**Inherits from:** [Component](./Component)

---

## Accessing Transform

Get a game object or component, then access its transform via the `.transform` property.

```lua
local cube = Find("cube_1")
local t = cube.transform
```

---

## Properties

| Property | Type | Access | Description |
|---|---|---|---|
| `position` | `Vector3` | read/write | World-space position of the object. |
| `localPosition` | `Vector3` | read/write | Position relative to the parent. If no parent, same as `position`. |
| `rotation` | `Quaternion` | read/write | World-space rotation as a quaternion. |
| `localRotation` | `Quaternion` | read/write | Rotation relative to the parent as a quaternion. |
| `eulerAngles` | `Vector3` | read/write | World-space rotation expressed in degrees as X, Y, Z Euler angles. |
| `localEulerAngles` | `Vector3` | read/write | Rotation relative to the parent expressed in degrees as X, Y, Z Euler angles. |
| `localScale` | `Vector3` | read/write | Scale relative to the parent. |
| `lossyScale` | `Vector3` | read only | World-space scale. Read only because it may be affected by non-uniform scaling in the parent hierarchy. |
| `forward` | `Vector3` | read/write | The object's blue (Z) axis in world space. Setting this rotates the object to face that direction. |
| `right` | `Vector3` | read/write | The object's red (X) axis in world space. |
| `up` | `Vector3` | read/write | The object's green (Y) axis in world space. |
| `parent` | `Transform` | read/write | The parent of this transform. Set to `nil` to unparent. |
| `root` | `Transform` | read only | The topmost transform in the hierarchy. Returns itself if it has no parent. |
| `childCount` | `number` | read only | The number of direct children this transform has. |
| `hierarchyCount` | `number` | read only | The total number of transforms in the hierarchy, including this one and all descendants. |

---

## Methods

### Movement & Rotation

#### `Translate(translation)`
Moves the transform by `translation` in local space.

| Parameter | Type | Description |
|---|---|---|
| `translation` | `Vector3` | The movement vector in local space. |

```lua
Find("cube_1").transform.Translate(Vector3.new(0, 0, 1)) -- move forward 1 unit
```

---

#### `Rotate(eulerAngles)`
Applies a rotation of the given Euler angles in local space.

| Parameter | Type | Description |
|---|---|---|
| `eulerAngles` | `Vector3` | The rotation to apply in degrees. |

```lua
Find("cube_1").transform.Rotate(Vector3.new(0, 90, 0)) -- rotate 90 degrees around Y axis
```

---

#### `RotateAround(point, axis, angle)`
Rotates the transform around a point in world space.

| Parameter | Type | Description |
|---|---|---|
| `point` | `Vector3` | The pivot point in world space. |
| `axis` | `Vector3` | The axis to rotate around. |
| `angle` | `number` | Degrees to rotate. |

```lua
local cube = Find("cube_1")
cube.transform.RotateAround(Vector3.new(0, 0, 0), Vector3.new(0, 1, 0), 45)
```

---

#### `LookAt(target)`
Rotates the transform so its forward vector points at `target`.

| Parameter | Type | Description |
|---|---|---|
| `target` | `Transform` | The transform to look at. |

```lua
local cube = Find("cube_1")
local target = Players[1]
cube.transform.LookAt(target.transform)
```

---

### Hierarchy

#### `SetParent(parent)`
Sets the parent of this transform.

| Parameter | Type | Description |
|---|---|---|
| `parent` | `Transform` | The transform to assign as parent. |

```lua
local child = Find("wheel")
local parent = Find("car")
child.transform.SetParent(parent.transform)
```

---

#### `DetachChildren()`
Unparents all children of this transform.

```lua
Find("car").transform.DetachChildren()
```

---

#### `GetChild(index)`
Returns the child transform at the given index.

| Parameter | Type | Description |
|---|---|---|
| `index` | `number` | Zero-based index of the child. |

**Returns:** `Transform` — the child transform at the given index.

```lua
local firstChild = Find("car").transform.GetChild(0)
```

---

#### `IsChildOf(parent)`
Returns `true` if this transform is a child or descendant of `parent`.

| Parameter | Type | Description |
|---|---|---|
| `parent` | `Transform` | The transform to check against. |

**Returns:** `boolean` — `true` if this transform is a child or descendant of `parent`, `false` otherwise.

```lua
local wheel = Find("wheel")
local car = Find("car")
if wheel.transform.IsChildOf(car.transform) then
    print("wheel is part of the car")
end
```

---

#### `Find(name)`
Finds a child transform by name. Searches only direct children, not the full descendant tree.

| Parameter | Type | Description |
|---|---|---|
| `name` | `string` | The name of the child to find. |

**Returns:** `Transform` — the matching child transform, or `nil` if not found.

> **Note:** This is a method on `Transform`, not the global `Find` function. Use this to search within a known parent rather than the whole scene.

```lua
local car = Find("car")
local wheel = car.transform.Find("wheel")
```

---

#### `SetSiblingIndex(index)`
Sets the position of this transform among its siblings.

| Parameter | Type | Description |
|---|---|---|
| `index` | `number` | The sibling index to assign. |

```lua
Find("cube_1").transform.SetSiblingIndex(0) -- move to the front
```

---

#### `GetSiblingIndex()`
Returns the sibling index of this transform.

**Returns:** `number` — the zero-based index of this transform among its siblings.

```lua
local i = Find("cube_1").transform.GetSiblingIndex()
```

---

### Coordinate Space Conversion

#### `TransformPoint(point)`
Converts a position from local space to world space.

| Parameter | Type | Description |
|---|---|---|
| `point` | `Vector3` | The position in local space. |

**Returns:** `Vector3` — the equivalent position in world space.

```lua
local worldPos = Find("cube_1").transform.TransformPoint(Vector3.new(0, 1, 0))
```

---

#### `InverseTransformPoint(point)`
Converts a position from world space to local space.

| Parameter | Type | Description |
|---|---|---|
| `point` | `Vector3` | The position in world space. |

**Returns:** `Vector3` — the equivalent position in local space.

```lua
local cube = Find("cube_1")
local localPos = cube.transform.InverseTransformPoint(Vector3.new(0, 0, 0))
```

---

#### `TransformDirection(direction)`
Converts a direction from local space to world space. Not affected by scale.

| Parameter | Type | Description |
|---|---|---|
| `direction` | `Vector3` | The direction in local space. |

**Returns:** `Vector3` — the equivalent direction in world space.

```lua
local worldDir = Find("cube_1").transform.TransformDirection(Vector3.new(0, 0, 1))
```

---

#### `InverseTransformDirection(direction)`
Converts a direction from world space to local space. Not affected by scale.

| Parameter | Type | Description |
|---|---|---|
| `direction` | `Vector3` | The direction in world space. |

**Returns:** `Vector3` — the equivalent direction in local space.

```lua
local localDir = Find("cube_1").transform.InverseTransformDirection(Vector3.new(0, 0, 1))
```

---

#### `TransformVector(vector)`
Converts a vector from local space to world space. Unlike `TransformDirection`, this is affected by scale.

| Parameter | Type | Description |
|---|---|---|
| `vector` | `Vector3` | The vector in local space. |

**Returns:** `Vector3` — the equivalent vector in world space.

```lua
local worldVec = Find("cube_1").transform.TransformVector(Vector3.new(1, 0, 0))
```

---

#### `InverseTransformVector(vector)`
Converts a vector from world space to local space. Unlike `InverseTransformDirection`, this is affected by scale.

| Parameter | Type | Description |
|---|---|---|
| `vector` | `Vector3` | The vector in world space. |

**Returns:** `Vector3` — the equivalent vector in local space.

```lua
local localVec = Find("cube_1").transform.InverseTransformVector(Vector3.new(1, 0, 0))
```