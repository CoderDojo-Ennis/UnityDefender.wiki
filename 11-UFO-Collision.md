While we're on the topic of colliders, let's do the same thing for the UFO prefab. Note these changes should be done on the outermost UFO prefab game object, not the model.

## Rigidbody

1. Select the _UFO_ prefab in prefab mode.

1. Add a **Rigidbody** component.

1. Un-check **Use Gravity** to prevent the UFOs just dropping onto the ground.

1. In **Constraints** check **Freeze Rotation** for _X_ and _Z_. This will keep our UFO level with the ground even after an impact.

## Colliders

1. Add a **Sphere Collider** and position this to line up with the dome/cockpit.

1. Add a **Mesh Collider**. This is going the be the collider for the main body of the UFO.

1. On the Mesh Collider check **Convex** and for the **Mesh** value select _UFO_body_.

![UFO Colliders](https://raw.githubusercontent.com/wiki/CoderDojo-Ennis/UnityDefender/Images/11_UfoColliders.png)

If you play the game now, the player ship should bounce off of the UFOs rather than just pass through them. We'll worry about dealing with the collisions in a later step.