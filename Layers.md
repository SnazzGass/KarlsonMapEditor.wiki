Unity uses a layer system. In Karlson, the layers are set up like this:

| Layer name            | Index | Bit mask             | Contains          |
| --------------------- | ----- | -------------------- | ----------------- |
| Default               | 0     | `1 << 0` = `1`       |                   |
| TransparentFX         | 1     | `1 << 1` = `2`       |                   |
| IgnoreRaycast         | 2     | `1 << 2` = `4`       |                   |
| Water                 | 4     | `1 << 4` = `16`      |                   |
| UI                    | 5     | `1 << 5` = `32`      |                   |
| Player                | 8     | `1 << 8` = `256`     | Players           |
| Ground                | 9     | `1 << 9` = `512`     | Walkable objects  |
| Object                | 10    | `1 << 10` = `1024`   | Holdable objects  |
| PP                    | 11    | `1 << 11` = `2048`   |                   |
| Enemy                 | 12    | `1 << 12` = `4096`   | Enemies           |
| Gun                   | 13    | `1 << 13` = `8192`   | Guns in the world |
| Bullet                | 14    | `1 << 14` = `16384`  | Bullets           |
| Equipable             | 15    | `1 << 15` = `32768`  |                   |
| CollideWithGroundOnly | 16    | `1 << 16` = `65536`  |                   |
| Glass                 | 17    | `1 << 17` = `131072` | Breakable glass   |

KME exposes a `Layer` enum to make working with layer bit masks easier. The enum uses the same name as the layer.

```Lua
mask = Layer.Default + Layer.Ground + Layer.Object

obj = Find("my_obj")
local hit = Raycast(obj.position, Vector3.down, mask)
if hit then
    print("obj is " .. str(hit.distance) .. " above the ground")
end
```

> **Note:** The enum value is the bit mask of the layer, not the layer index.

```Lua
-- DO NOT DO THIS
game_obj.layer = Layer.Ground

-- Do this
game_obj.layer = 9
```