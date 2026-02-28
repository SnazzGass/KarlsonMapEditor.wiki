The `Trigger` component is added to a game object when it is set to the trigger type in the level editor. It exposes three callback properties that are invoked when other game objects interact with the trigger volume. For more information about using triggers, see [Triggers](./Triggers).

**Inherits from:** [Component](./Component)

---

## Accessing Trigger

```lua
local trigger = Find("trigger_obj").GetComponent("Trigger")
```

---

## Properties

| Property | Type | Access | Description |
|---|---|---|---|
| `Enter` | `function` | read/write | Called when a game object enters the trigger volume. Receives the entering `GameObject` as an argument. |
| `Exit` | `function` | read/write | Called when a game object exits the trigger volume. Receives the exiting `GameObject` as an argument. |
| `Stay` | `function` | read/write | Called every physics step while a game object remains inside the trigger volume. Receives the staying `GameObject` as an argument. |

```lua
local trigger = Find("trigger_obj").GetComponent("Trigger")

trigger.Enter = function(go)
    print(go.name .. " entered the trigger")
end

trigger.Exit = function(go)
    print(go.name .. " exited the trigger")
end
```