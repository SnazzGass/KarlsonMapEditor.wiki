The `Object` class is the base class for all Unity objects. All other Unity interface classes inherit from it, either directly or indirectly.

---

## Properties

| Property | Type | Access | Description |
|---|---|---|---|
| `name` | `string` | read/write | The name of the object. |

---

## Static Methods

#### `FindObjectOfType(typeName)`
Returns the first active loaded object of the given type.

| Parameter | Type | Description |
|---|---|---|
| `typeName` | `string` | The namespace, the fully qualified name of the component to search for, and the name of the assembly. |

**Returns:** `Object` — the first active object of the given type, or `nil` if none is found.

```lua
local light = Object.FindObjectOfType("UnityEngine.Light, UnityEngine")
```

---

#### `FindObjectsOfType(typeName)`
Returns all active loaded objects of the given type.

| Parameter | Type | Description |
|---|---|---|
| `typeName` | `string` | The namespace, the fully qualified name of the component to search for, and the name of the assembly. |

**Returns:** `table` — a table of all active objects of the given type, numerically indexed.

```lua
local lights = Object.FindObjectsOfType("UnityEngine.Light, UnityEngine")
for i, light in ipairs(lights) do
    print(light.name)
end
```

---

## Globals

The following methods are available as global functions. See [Global Methods](./Global-Methods) for full documentation.

| Method | Description |
|---|---|
| `Destroy(obj)` | Destroys the given object. |
| `Instantiate(obj)` | Clones the given object. |