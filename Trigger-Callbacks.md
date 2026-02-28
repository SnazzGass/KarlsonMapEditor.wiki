Triggers allow you to run Lua code when game objects enter, exit, or stay inside a trigger volume. To use triggers, an object must be set to the trigger type in the level editor, which automatically adds a `Trigger` component to it.

For a full reference of the `Trigger` component, see [Trigger](./Trigger).

---

## Setting Up a Trigger

Retrieve the `Trigger` component from a trigger object and assign functions to its callback properties.

```lua
local trigger = Find("trigger_obj").GetComponent("Trigger")

trigger.Enter = function(go)
    print(go.name .. " entered the trigger")
end
```

The callback function receives the `GameObject` that interacted with the trigger as its only argument.

---

## Callbacks

### Enter
Called once when a game object first enters the trigger volume.

```lua
trigger.Enter = function(go)
    print(go.name .. " entered")
end
```

---

### Exit
Called once when a game object leaves the trigger volume.

```lua
trigger.Exit = function(go)
    print(go.name .. " exited")
end
```

---

### Stay
Called every physics step while a game object remains inside the trigger volume. Use this sparingly as it runs frequently.

```lua
trigger.Stay = function(go)
    print(go.name .. " is inside the trigger")
end
```

---

## Checking for the Player

Use the global `IsPlayer` function to check if the game object that entered the trigger is a player.

```lua
trigger.Enter = function(go)
    if IsPlayer(go) then
        go.GetComponent("PlayerMovement").Win()
    end
end
```

---

## Using Named Functions

You can also assign named functions to trigger callbacks instead of inline anonymous functions. This is useful if multiple triggers share the same behavior.

```lua
function GravityUp(go)
    local rb = go.GetComponent("Rigidbody")
    if (rb ~= nil) then
        rb.AddForce(Vector3.new(0, 100, 0))
    end
end

Find("trigger_1").GetComponent("Trigger").Stay = GravityUp
Find("trigger_2").GetComponent("Trigger").Stay = GravityUp
```