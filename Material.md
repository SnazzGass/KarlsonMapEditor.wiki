A `Material` controls the visual appearance of a game object's surface, including its color, textures, and rendering properties.

**Inherits from:** [Object](./Object)

---

## Instantiation

A new material can be created in two ways:

```lua
-- Create a new material with default properties
local mat = Material.new()

-- Create a copy of an existing material
local cube = Find("cube_1")
local copy = Material.new(cube.material)
```

---

## Properties

| Property              | Type      | Access     | Description                                                                                                                          |
| --------------------- | --------- | ---------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| `color`               | `Color`   | read/write | The main color of the material.                                                                                                      |
| `mainTexture`         | `Texture` | read/write | The main texture of the material.                                                                                                    |
| `normalTexture`       | `Texture` | read/write | The normal map texture of the material.                                                                                              |
| `metalicGlossTexture` | `Texture` | read/write | The metallic gloss map texture of the material.                                                                                      |
| `textureOffset`       | `Vector2` | read/write | The offset of all textures on the material. Setting this affects the main, normal, and metallic gloss textures simultaneously.       |
| `textureScale`        | `Vector2` | read/write | The tiling scale of all textures on the material. Setting this affects the main, normal, and metallic gloss textures simultaneously. |
| `mode`                | `string`  | read/write | The shader blend mode of the material. See [Blend Modes](#blend-modes) below.                                                        |
| `metallic`            | `number`  | read/write | The metallic value of the material, between `0` and `1`.                                                                             |
| `glossiness`          | `number`  | read/write | The glossiness (smoothness) value of the material, between `0` and `1`.                                                              |
| `specularHighlight`   | `boolean` | read/write | Whether specular highlights are enabled.                                                                                             |
| `specularReflection`  | `boolean` | read/write | Whether glossy reflections are enabled.                                                                                              |

---

## Blend Modes

The `mode` property accepts one of the following values from the `ShaderBlendMode` enum:

| Value                         | Description                                                                           |
| ----------------------------- | ------------------------------------------------------------------------------------- |
| `ShaderBlendMode.Opaque`      | Fully opaque. No transparency. Default for most objects.                              |
| `ShaderBlendMode.Cutout`      | Hard-edged transparency, using the alpha channel as a cutout mask.                    |
| `ShaderBlendMode.Fade`        | Soft transparency that fades the entire surface, including specular highlights.       |
| `ShaderBlendMode.Transparent` | Physically realistic transparency that preserves specular highlights and reflections. |

```lua
local cube = Find("cube_1")
cube.material.mode = ShaderBlendMode.Transparent
cube.material.color = Color.new(1, 1, 1, 0.5)
```