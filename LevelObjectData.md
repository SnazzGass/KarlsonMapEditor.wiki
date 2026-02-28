# LevelObjectData

`LevelObjectData` holds the data representation of an object in the level. KME uses these to store level game objects before they are loaded in.

They can be used to create new `GameObject`s at runtime.

---

## Instantiation

```lua
-- Create a new empty LevelObjectData
local data = LevelObjectData.new()

-- Create a copy of an existing LevelObjectData
local copy = LevelObjectData.new(data)
```

---

## Example

```lua
local data = LevelObjectData.new()
data.Type = LevelObjectDataType.Geometry
data.Shape = Geometry.Cylinder
data.Position = Vector3.new(3, 3, 3)
data.Scale = Vector3.new(5, 1, 5)
local cylinder = data.LoadObject(Root)
```

---

## Properties

| Property | Type | Access | Description |
|---|---|---|---|
| `Type` | `LevelObjectDataType` | read/write | The type of object this data represents. See [LevelObjectDataType](#levelobjectdatatype). |
| `Position` | `Vector3` | read/write | The position of the object in world space. |
| `Rotation` | `Vector3` | read/write | The rotation of the object in Euler angles. |
| `Scale` | `Vector3` | read/write | The scale of the object. |
| `Name` | `string` | read/write | The name of the object. |
| `PrefabId` | `PrefabType` | read/write | The prefab to use when `Type` is `Prefab`. See [PrefabType](#prefabtype). |
| `PrefabData` | `number` | read/write | Additional data associated with the prefab. |
| `Shape` | `GeometryShape` | read/write | The geometry shape to use when `Type` is `Geometry`. See [GeometryShape](#geometryshape). |
| `MaterialId` | `number` | read/write | The ID of the material to apply to the object. |
| `UVNormalizedScale` | `number` | read/write | The UV scale of the object's texture, normalized to its size. |
| `Bounce` | `boolean` | read/write | Whether the object has a bouncy physics material. |
| `Glass` | `boolean` | read/write | Whether the object is glass. |
| `Lava` | `boolean` | read/write | Whether the object is lava. |
| `MarkAsObject` | `boolean` | read/write | Whether the object is marked as an object rather than geometry. |
| `Color` | `Color` | read/write | The color of the object. |
| `SpotLight` | `boolean` | read/write | Whether the light is a spot light. Only relevant when `Type` is `Light`. |
| `Intensity` | `number` | read/write | The intensity of the light. Only relevant when `Type` is `Light`. |
| `Range` | `number` | read/write | The range of the light. Only relevant when `Type` is `Light`. |
| `SpotAngle` | `number` | read/write | The angle of the spot light cone in degrees. Only relevant when `Type` is `Light` and `SpotLight` is `true`. |

---

## Methods

#### `LoadObject(parent, originalScale)`
Creates a `GameObject` from this `LevelObjectData` and adds it to the scene.

| Parameter | Type | Description |
|---|---|---|
| `parent` | `GameObject` | The parent of the instantiated game object. It is recommended to set this to `Root`. |
| `originalScale` | `boolean` | If `true`, uses the prefab's default scale instead of `Scale`. Useful for prefabs which have a predefined scale. Defaults to `false`. |

**Returns:** `GameObject` — the instantiated game object.

```lua
local data = LevelObjectData.new()
data.Type = LevelObjectDataType.Prefab
data.PrefabId = Prefab.Barrel
data.Position = Vector3.new(0, 1, 0)
local barrel = data.LoadObject(Root, true) -- use the barrel's default scale
```

---

## LevelObjectDataType

The `Type` property accepts values from the `LevelObjectDataType` enum:

| Value | Description |
|---|---|
| `LevelObjectDataType.Geometry` | A geometric shape such as a cube or cylinder. |
| `LevelObjectDataType.Prefab` | A prefabricated object such as a gun or barrel. |
| `LevelObjectDataType.Light` | A light source. |
| `LevelObjectDataType.Text` | A text display object. |
| `LevelObjectDataType.Internal` | An internal KME object. Not intended for use in scripts. |

---

## GeometryShape

The `Shape` property accepts values from the `GeometryShape` enum:

| Value |
|---|
| `Geometry.Cube` |
| `Geometry.Sphere` |
| `Geometry.Cylinder` |
| `Geometry.Plane` |
| `Geometry.SquarePyramid` |
| `Geometry.TrianglePrism` |
| `Geometry.QuarterPyramid` |
| `Geometry.QuarterPipe` |

---

## PrefabType

The `PrefabId` property accepts values from the `PrefabType` enum:

| Value |
|---|
| `Prefab.Pistol` |
| `Prefab.Ak47` |
| `Prefab.Shotgun` |
| `Prefab.Boomer` |
| `Prefab.Grappler` |
| `Prefab.DummyGrappler` |
| `Prefab.Table` |
| `Prefab.Barrel` |
| `Prefab.Locker` |
| `Prefab.Screen` |
| `Prefab.Milk` |
| `Prefab.Enemy` |