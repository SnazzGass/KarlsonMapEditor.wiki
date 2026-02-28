The `TextMeshPro` component renders text in the scene. This component exists on text display objects in the level.

**Inherits from:** [Component](./Component)

---

## Accessing TextMeshPro

```lua
local label = Find("my_text_object").GetComponent("TextMeshPro")
```

---

## Properties

| Property | Type | Access | Description |
|---|---|---|---|
| `text` | `string` | read/write | The text content displayed by this component. |
| `color` | `Color` | read/write | The color of the displayed text. |

```lua
local label = Find("my_text_object").GetComponent("TextMeshPro")
label.text = "Hello, world!"
label.color = Color.new(1, 0, 0, 1)
```