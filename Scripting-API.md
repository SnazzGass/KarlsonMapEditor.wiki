# Preface <!-- omit in toc -->

KME v4.3 brings a complete overhaul for custom scripts. You can now script your level in Lua.
You can [learn more about Lua here](https://www.lua.org/pil/contents.html).
KME uses a interpreter known as [Moonsharp](https://www.moonsharp.org/). There are a few differences between Moonsharp and Lua, [documented here](https://www.moonsharp.org/moonluadifferences.html).

# Contents <!-- omit in toc -->

- [Globals](#globals)
  - [Methods](#methods)
  - [Enums](#enums)
  - [Variables](#variables)
- [Interfaces](#interfaces)
  - [Structs](#structs)
  - [Objects](#objects)
    - [GameObject](#gameobject)
    - [LevelObjectData](#levelobjectdata)
      - [Constructors](#constructors)
      - [Methods](#methods-1)
      - [Properties](#properties)
- [Callbacks](#callbacks)

# Globals

## Methods

`FindObject(string name)`

## Enums

`LevelObjectDataType`

`GeometryShape`

`PrefabType`

`LightType`

## Variables

`Root`

The root GameObject containing the head of the level hierarchy. In this object's children are all Groups, Geometry, Text Displays, and Lights, but does not contain any Prefabs, the Global Light, or the Player

`Player`

The GameObject that is the player.

`Sun`

The global light GameObject.

# Interfaces

Several common Unity types have interfaces, A static member is registered in the globals table under the same name that unity uses. You can construct instances by calling `<type>.new()`.

```
local vec = Vector3.new(1, 2, 3)
```

They contain the same methods and properties described in the [unity documentation](https://docs.unity3d.com/Manual/index.html).

There are also KME-specific interfaces.

## Structs

- [Vector3](https://docs.unity3d.com/ScriptReference/Vector3.html)
- [Color](https://docs.unity3d.com/ScriptReference/Color.html)
- [Quaternion](https://docs.unity3d.com/ScriptReference/Quaternion.html)



```
local vec = Vector3.up
print(vec) --> Vector3(0, 1, 0)

vec = vec * 4
print(vec) --> Vector3(0, 4, 0)

vec = Vector3.ClampMagnitude(vec, 2)
print(vec) --> Vector3(0, 2, 0)
```


## Objects

- [GameObject](https://docs.unity3d.com/ScriptReference/GameObject.html)
- [Transform](https://docs.unity3d.com/ScriptReference/Transform.html)
- [LevelObjectData](#levelobjectdata)


### GameObject

GameObjects can be obtained by getting an object already present in the level, or by using LevelObjectData to create new ones.

```
local go1 = FindObject("platform")
local go2 = Player
```

### LevelObjectData

This class holds data about objects in the level. It is used to create new GameObjects.

```
local data = LevelObjectData.new()
data.Type = LevelObjectDataType.Geometry
data.ShapeId = Geometry.Cylinder
data.Position = Vector3.new(3, 3, 3)
data.Scale = Vector3.new(5, 1, 5)

local wide_cylinder = data.LoadObject(Root)
```

#### Constructors

`LevelObjectData.new()`

Creates a new empty LevelObjectData

`LevelObjectData.new(LevelObjectData other)`

Creates a copy of another LevelObjectData

#### Methods

`GameObject LevelObjectData:LoadObject(GameObject parent, bool originalScale=false)`

Creates a GameObject from the LevelObjectData.

`GameObject parent`

The parent of the instantiated GameObject. recommend setting this to Root.

`bool originalScale`

Controls weather to use the GameObject's default scale instead of the `LevelObjectData.Scale`. Use this for prefabs, which have a predefined scale when instantiated.

#### Properties

`LevelObjectDataType Type`

`Vector3 Position`

`Vector3 Rotation`

`Vector3 Scale`

`string Name`

`Prefab PrefabId`

`number PrefabData`

`Geometry Shape`

`number MaterialId`

`number UVNormalizedScale`

`bool Bounce`

`bool Glass`

`bool Lava`

`bool MarkAsObject`

`Color Color`

`LightType LightType`

`number Intensity`

`number Range`

`number SpotAngle`


# Callbacks

KME will call some of your functions.


`function OnWin(GameObject milk)`

Called when the player touches the milk. Returning true will prevent winning, and let game continue to play.

`GameObject milk`

The milk instance that was touched

`function OnGlass(GameObject glass, GameObject other, number break_reason)`

Called when a glass object is about to be broken

- return a positive value to destroy without particles or slo-mo
- return a negative value to ignore destruction
- return 0 to continue with regular glass destruction

`GameObject glass`

The glass instance

`GameObject other`

The other instance of what collided

`number break_reason`

the reason why the glass will break

    0 - Unknown
    1 - By Player Collider
    2 - By Bullet
    3 - From Boomer Explosion (not bullet)


`function Update(number delta_time)`

Unity's Update callback that runs every frame

`number delta_time`

The in-game time since last frame. Affected by slo-mo and equal to 0 when the game is paused.


`function FixedUpdate(number delta_time)`

Unity's Physics Update callback that runs every physics frame.
Barring lag, this function is called 50 times per second, or 15 times per second while in slo-mo. It is not called while the game is paused.

`number delta_time`

The in-game time since the last physics frame. This value should always target 0.02 seconds.