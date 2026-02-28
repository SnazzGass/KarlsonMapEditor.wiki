The `Rigidbody` component puts a game object under control of Unity's physics engine, allowing it to be affected by gravity, forces, and collisions. Most objects do not have a Rigidbody by default — use `AddComponent` to attach one at runtime.

**Inherits from:** [Component](./Component)

---

## Accessing Rigidbody

```lua
-- Add a Rigidbody to an object that doesn't have one
local rb = Find("cube_1").AddComponent(Rigidbody)

-- Get an existing Rigidbody from an object that already has one
local rb = Find("gun_1").GetComponent("Rigidbody")
```

---

## Properties

| Property                   | Type                     | Access     | Description                                                                                                                 |
| -------------------------- | ------------------------ | ---------- | --------------------------------------------------------------------------------------------------------------------------- |
| `velocity`                 | `Vector3`                | read/write | The current velocity of the rigidbody in world space. Prefer `AddForce` over setting this directly in most cases.           |
| `angularVelocity`          | `Vector3`                | read/write | The angular velocity of the rigidbody in radians per second.                                                                |
| `mass`                     | `number`                 | read/write | The mass of the rigidbody in kilograms.                                                                                     |
| `drag`                     | `number`                 | read/write | The amount of air resistance that slows down linear movement.                                                               |
| `angularDrag`              | `number`                 | read/write | The amount of air resistance that slows down rotational movement.                                                           |
| `useGravity`               | `boolean`                | read/write | Whether the rigidbody is affected by gravity.                                                                               |
| `isKinematic`              | `boolean`                | read/write | If `true`, the rigidbody is not affected by physics forces. It can still affect other rigidbodies through collisions.       |
| `freezeRotation`           | `boolean`                | read/write | If `true`, the physics engine will not rotate the rigidbody. Rotation can still be set directly.                            |
| `constraints`              | `RigidbodyConstraints`   | read/write | Restricts movement or rotation on individual axes.                                                                          |
| `collisionDetectionMode`   | `CollisionDetectionMode` | read/write | Controls how collisions are detected. Use continuous modes for fast-moving objects to avoid tunneling.                      |
| `interpolation`            | `RigidbodyInterpolation` | read/write | Controls how the rigidbody's position is smoothed between physics steps.                                                    |
| `centerOfMass`             | `Vector3`                | read/write | The center of mass in local space. Overrides the automatically calculated value when set.                                   |
| `worldCenterOfMass`        | `Vector3`                | read only  | The center of mass in world space.                                                                                          |
| `inertiaTensor`            | `Vector3`                | read/write | The inertia tensor of the rigidbody, which controls resistance to rotational forces on each axis.                           |
| `inertiaTensorRotation`    | `Quaternion`             | read/write | The rotation of the inertia tensor.                                                                                         |
| `maxAngularVelocity`       | `number`                 | read/write | The maximum rotational speed of the rigidbody in radians per second. Default is 7.                                          |
| `maxDepenetrationVelocity` | `number`                 | read/write | The maximum speed at which the rigidbody can be pushed out of overlapping geometry.                                         |
| `sleepThreshold`           | `number`                 | read/write | The energy threshold below which the rigidbody will go to sleep and be excluded from physics calculations.                  |
| `detectCollisions`         | `boolean`                | read/write | Whether collision detection is enabled. Disabling this does not disable trigger events.                                     |
| `position`                 | `Vector3`                | read/write | The position of the rigidbody in world space. Use this instead of `Transform.position` when moving a kinematic rigidbody.   |
| `rotation`                 | `Quaternion`             | read/write | The rotation of the rigidbody in world space. Use this instead of `Transform.rotation` when rotating a kinematic rigidbody. |
| `solverIterations`         | `number`                 | read/write | The number of physics solver iterations for this rigidbody. Higher values improve accuracy at the cost of performance.      |
| `solverVelocityIterations` | `number`                 | read/write | The number of velocity solver iterations for this rigidbody. Higher values improve accuracy of bounce and friction.         |

---

## Methods

### Forces & Movement

#### `AddForce(force)`
Applies a force to the rigidbody in world space.

| Parameter | Type      | Description                               |
| --------- | --------- | ----------------------------------------- |
| `force`   | `Vector3` | The force vector to apply in world space. |

```lua
local rb = Find("cube_1").AddComponent(Rigidbody)
rb.AddForce(Vector3.new(0, 500, 0))
```

---

#### `AddRelativeForce(force)`
Applies a force to the rigidbody in local space.

| Parameter | Type      | Description                               |
| --------- | --------- | ----------------------------------------- |
| `force`   | `Vector3` | The force vector to apply in local space. |

```lua
local rb = Find("cube_1").AddComponent(Rigidbody)
rb.AddRelativeForce(Vector3.new(0, 0, 100))
```

---

#### `AddForceAtPosition(force, position)`
Applies a force at a specific point in world space. This can apply both linear and rotational force depending on where it is applied relative to the center of mass.

| Parameter  | Type      | Description                                     |
| ---------- | --------- | ----------------------------------------------- |
| `force`    | `Vector3` | The force vector to apply.                      |
| `position` | `Vector3` | The point in world space to apply the force at. |

```lua
local rb = Find("cube_1").AddComponent(Rigidbody)
rb.AddForceAtPosition(Vector3.new(0, 100, 0), Vector3.new(1, 0, 0))
```

---

#### `AddTorque(torque)`
Applies a rotational force to the rigidbody in world space.

| Parameter | Type      | Description                                |
| --------- | --------- | ------------------------------------------ |
| `torque`  | `Vector3` | The torque vector to apply in world space. |

```lua
local rb = Find("cube_1").AddComponent(Rigidbody)
rb.AddTorque(Vector3.new(0, 10, 0))
```

---

#### `AddRelativeTorque(torque)`
Applies a rotational force to the rigidbody in local space.

| Parameter | Type      | Description                                |
| --------- | --------- | ------------------------------------------ |
| `torque`  | `Vector3` | The torque vector to apply in local space. |

```lua
local rb = Find("cube_1").AddComponent(Rigidbody)
rb.AddRelativeTorque(Vector3.new(0, 10, 0))
```

---

#### `AddExplosionForce(force, position, radius, upwardsModifier)`
Applies a force that simulates an explosion, pushing the rigidbody away from a point. The force falls off with distance.

| Parameter         | Type      | Description                                                                                                   |
| ----------------- | --------- | ------------------------------------------------------------------------------------------------------------- |
| `force`           | `number`  | The peak force of the explosion.                                                                              |
| `position`        | `Vector3` | The center of the explosion in world space.                                                                   |
| `radius`          | `number`  | The radius within which the explosion has effect.                                                             |
| `upwardsModifier` | `number`  | Adjusts the apparent origin of the explosion upward, producing a more natural arc. Use `0` for no adjustment. |

```lua
local barrel = Find("barrel")
local rb = barrel.GetComponent("Rigidbody")
rb.AddExplosionForce(500, Vector3.new(0, 0, 0), 10, 1)
```

---

#### `MovePosition(position)`
Moves the rigidbody to a position, respecting interpolation settings. Intended for kinematic rigidbodies.

| Parameter  | Type      | Description                         |
| ---------- | --------- | ----------------------------------- |
| `position` | `Vector3` | The target position in world space. |

```lua
local rb = Find("platform").GetComponent("Rigidbody")
rb.MovePosition(Vector3.new(0, 5, 0))
```

---

#### `MoveRotation(rotation)`
Rotates the rigidbody to a given rotation, respecting interpolation settings. Intended for kinematic rigidbodies.

| Parameter  | Type         | Description          |
| ---------- | ------------ | -------------------- |
| `rotation` | `Quaternion` | The target rotation. |

```lua
local rb = Find("platform").GetComponent("Rigidbody")
rb.MoveRotation(Quaternion.Euler(0, 90, 0))
```

---

### Velocity Queries

#### `GetPointVelocity(point)`
Returns the velocity of the rigidbody at a specific point in world space, accounting for both linear and angular velocity.

| Parameter | Type      | Description                        |
| --------- | --------- | ---------------------------------- |
| `point`   | `Vector3` | The point in world space to query. |

**Returns:** `Vector3` — the velocity at the given point in world space.

```lua
local rb = Find("cube_1").GetComponent("Rigidbody")
local vel = rb.GetPointVelocity(Vector3.new(1, 0, 0))
```

---

#### `GetRelativePointVelocity(point)`
Returns the velocity of the rigidbody at a specific point in local space, accounting for both linear and angular velocity.

| Parameter | Type      | Description                        |
| --------- | --------- | ---------------------------------- |
| `point`   | `Vector3` | The point in local space to query. |

**Returns:** `Vector3` — the velocity at the given point in world space.

```lua
local rb = Find("cube_1").GetComponent("Rigidbody")
local vel = rb.GetRelativePointVelocity(Vector3.new(0, 0, 1))
```

---

### Sleeping

#### `Sleep()`
Forces the rigidbody to sleep, excluding it from physics calculations until woken.

```lua
Find("cube_1").GetComponent("Rigidbody").Sleep()
```

---

#### `WakeUp()`
Forces the rigidbody to wake up and re-enter physics calculations.

```lua
Find("cube_1").GetComponent("Rigidbody").WakeUp()
```

---

#### `IsSleeping()`
Returns whether the rigidbody is currently sleeping.

**Returns:** `boolean` — `true` if the rigidbody is sleeping, `false` otherwise.

```lua
local rb = Find("cube_1").GetComponent("Rigidbody")
if rb.IsSleeping() then
    print("rigidbody is asleep")
end
```

---

### Bounds

#### `ClosestPointOnBounds(point)`
Returns the closest point on the rigidbody's bounding box to the given point in world space.

| Parameter | Type      | Description                                |
| --------- | --------- | ------------------------------------------ |
| `point`   | `Vector3` | The point in world space to check against. |

**Returns:** `Vector3` — the closest point on the bounding box in world space.

```lua
local rb = Find("cube_1").GetComponent("Rigidbody")
local closest = rb.ClosestPointOnBounds(Vector3.new(10, 0, 0))
```