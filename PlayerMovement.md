The `PlayerMovement` interface provides access to the player's state and actions. In singleplayer there is one player, but KMP levels may have 0 or more players.

**Inherits from:** [Component](./component)

---

## Accessing PlayerMovement

Players are accessed via the global `Players` table, which is numerically indexed.

```lua
-- Get the first (or only) player
local player = Players[1]

-- Iterate over all players (preferred)
for i, player in ipairs(Players) do
    print(player.name)
end
```

---

## Properties

| Property    | Type      | Access    | Description                                    |
| ----------- | --------- | --------- | ---------------------------------------------- |
| `grounded`  | `boolean` | read only | Whether the player is currently on the ground. |
| `crouching` | `boolean` | read only | Whether the player is currently crouching.     |
| `dead`      | `boolean` | read only | Whether the player is currently dead.          |
| `hasGun`    | `boolean` | read only | Whether the player currently has a gun.        |

---

## Methods

#### `Kill()`
Kills the player.

```lua
for i, player in ipairs(Players) do
    -- if the player flys too close to the sun
    if player.transform.position.y = 100 then
        player.Kill()
    end
end
```

---

#### `Win()`
Triggers the win condition for the level.

```lua
Players[1].Win()
```