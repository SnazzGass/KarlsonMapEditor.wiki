Global variables are set up automatically when the level starts and are available anywhere in your script.

---

## `Root`
**Type:** `GameObject`

The parent game object of all level objects. When creating new game objects at runtime, parent them to `Root` to keep the scene hierarchy organised.

```lua
local data = LevelObjectData.new()
data.Shape = Geometry.Cube
local cube = data.LoadObject(Root)
```

---

## `Sun`
**Type:** `GameObject`

The scene's directional light game object. Use `GetComponent` to access and modify its `Light` component.

```lua
local sun = Sun.GetComponent("Light")
sun.color = Color.new(1, 0.5, 0, 1)
```

---

## `Players`
**Type:** `table`

A numerically indexed table of all players in the level. In singleplayer there is only one player, accessible at `Players[1]`. In a KMP level there may be more, and the table can be iterated with `ipairs`.

See [PlayerMovement](./playermovement) for the full player interface.

```lua
-- Singleplayer only
local player = Players[1]
print("player is " .. player.dead and "dead" or "alive")

-- Singleplayer or Multiplayer (preferred)
for i, player in ipairs(Players) do -- Iterating over all players
    print("player " .. i .. " is " .. (player.dead and "dead" or "alive"))
end
```