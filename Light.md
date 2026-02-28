The `Light` component adds a light source to a game object. In KME, lights are either point lights or spot lights. The directional light (the Sun) is available via the `Sun` global but its type cannot be changed.

**Inherits from:** [Component](./Component)

---

## Accessing Light

```lua
-- Get a light component from an object in the scene
local light = Find("my_light").GetComponent("Light")

-- Access the global directional light
local sun = Sun.GetComponent("Light")
```

---

## Properties

| Property | Type | Access | Description |
|---|---|---|---|
| `color` | `Color` | read/write | The color of the light. |
| `intensity` | `number` | read/write | The brightness of the light. |
| `range` | `number` | read/write | The range over which the light has effect. Does not apply to directional lights. |
| `spotAngle` | `number` | read/write | The angle in degrees of the spot light's cone. Only has effect when `spotLight` is `true`. |
| `spotLight` | `boolean` | read/write | `true` for a spot light, `false` for a point light. Has no effect on the directional Sun light. |

```lua
local light = Find("my_light").GetComponent("Light")
light.spotLight = true
light.spotAngle = 45
light.intensity = 2
light.color = Color.new(1, 0.8, 0.6, 1)
```