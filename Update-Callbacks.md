KME allows you to run Lua code every frame or every physics step by defining `Update` and `FixedUpdate` functions in your script. These work similarly to Unity's `MonoBehaviour.Update` and `MonoBehaviour.FixedUpdate`.

---

## Update

`Update` is called once per frame. The `delta_time` argument reflects in-game time, meaning it is affected by slow motion and is equal to `0` when the game is paused.

| Parameter | Type | Description |
|---|---|---|
| `delta_time` | `number` | The in-game time in seconds since the last frame. Affected by slo-mo and equal to `0` when paused. |

```lua
function Update(delta_time)
    print("frame time: " .. delta_time)
end
```

---

## FixedUpdate

`FixedUpdate` is called once per physics step at a fixed interval. Barring lag, this is 50 times per second at normal speed, or 15 times per second in slo-mo. It is not called while the game is paused.

| Parameter | Type | Description |
|---|---|---|
| `fixed_delta_time` | `number` | The in-game time in seconds since the last physics step. This value should always target `0.02` seconds. |

```lua
function FixedUpdate(fixed_delta_time)
    local rb = Find("cube_1").GetComponent("Rigidbody")
    rb.AddForce(Vector3.new(0, 0, 10))
end
```

---

## Using Both

Both callbacks can be defined in the same script.

```lua
local rb = Find("cube_1").GetComponent("Rigidbody")

function Update(delta_time)
    -- runs every frame
end

function FixedUpdate(fixed_delta_time)
    -- runs every physics step
    rb.AddForce(Vector3.new(0, 0, 10))
end
```

> **Note:** Caching references to game objects and components outside of the callback functions, as shown above, is recommended over calling `Find` or `GetComponent` every frame.