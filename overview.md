# Overview

KME v5.1 brings a complete overhaul for custom scripts. You can now script your level in Lua.

You can [learn more about Lua here](https://www.lua.org/pil/contents.html).

KME uses a interpreter known as [Moonsharp](https://www.moonsharp.org/). There are a few differences between Moonsharp and Lua, [documented here](https://www.moonsharp.org/moonluadifferences.html).

## Interfaces

Interfaces are variables, methods, and classes that your Lua script can use to interact with a level. KME *exposes* these members to allow your Lua script to use them.

### Structs

Several common structs have been exposed to Lua. A static member of each type is registered in the globals table. 

You can construct instances by calling `<type>.new()`.
```Lua
local vec = Vector3.new(1, 2, 3)
```

For more information, see: [Structs](./structs)

### Classes

Class interfaces are used to control unity objects. Some of these classes mirror the members of unity's built in classes very closely. A static member is registered in the globals table unless the class is a component. 

For non-component classes, you can construct instances by calling `<type>.new()`. For component classes, they need to be added to a GameObject.
```Lua
local game_obj = GameObject.new()
local light_component = game_obj.AddComponent("UnityEngine.Light, UnityEngine")
```

---

In most cases, the game objects you want your Lua script to interact with already exist in the level. You can access them by name using the `Find` global method.

First, set the name to something unique in the level editor, then find it like this:

```Lua
local game_obj = Find("some_unique_name")
-- do something with game_obj...
```

If you want to get all game objects with the same name, use `FindAll`.
```Lua
local game_obj_table = FindAll("some_name")

for _, game_obj in ipairs(game_obj_table) do
    -- do something with game_obj...
end
```

You should avoid repeatedly using `Find` and `FindAll` where possible. Instead, store the references to game objects and reuse them.

---

Interface objects can be destroyed using the `Destroy` global method.

> **Note:** the object is still truthy after it is destroyed. You can check if the object still exists by checking if the object is equal to `nil`.
```Lua
local my_object = GameObject.new()

Destroy(my_object)

-- DO NOT USE THIS
if my_object then
    -- do something with my_object...
end

-- Use this instead
if my_object ~= nil then
    -- do something with my_object...
end
```

## Callbacks

KME also allows you to set up functions that are called whenever something happens in the level. These functions are called callbacks.

```Lua
local cube = Find("Cube_1")
local degrees_per_second = 60

-- FixedUpdate is a callback function that gets called every physics step
-- This runs every 0.02 seconds
function FixedUpdate(fixed_delta_time)
    cube.transform.rotation = cube.transform.rotation * Quaternion.Euler(0, fixed_delta_time * degrees_per_second, 0)
end
```