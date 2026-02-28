The following Unity structs are exposed to Lua scripts. All of their properties, methods, and operators are available as documented in the Unity Scripting API, with one exception: constructors use the `.new()` syntax instead of the standard C# `new` keyword.

| Struct       | Unity Documentation                                                    |
| ------------ | ---------------------------------------------------------------------- |
| `Vector2`    | [Unity Docs](https://docs.unity3d.com/ScriptReference/Vector2.html)    |
| `Vector3`    | [Unity Docs](https://docs.unity3d.com/ScriptReference/Vector3.html)    |
| `Quaternion` | [Unity Docs](https://docs.unity3d.com/ScriptReference/Quaternion.html) |
| `Color`      | [Unity Docs](https://docs.unity3d.com/ScriptReference/Color.html)      |

---

## Constructors

Use `.new()` to create a new instance of a struct:

```lua
local vec = Vector3.new(1, 2, 3)
local col = Color.new(1, 0, 0, 1)
```
