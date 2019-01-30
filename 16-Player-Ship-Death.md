The game looks really cool, but it's not **FUN**. That's because there's no danger. Let's make it possible for the player's ship to be destroyed.

![Ship Death](https://raw.githubusercontent.com/wiki/CoderDojo-Ennis/UnityDefender/Images/16_ShipDeath.gif)

## Player Ship Chunks

We'll make another 3D model of the player's ship broken up into pieces the same as we did for the UFO.

![Ship Chunks](https://raw.githubusercontent.com/wiki/CoderDojo-Ennis/UnityDefender/Images/16_ShipChunks.jpg)

1. Start **Blender** and delete the cube, light, and camera.

1. **File - Import - Wavefront (.obj)** and select _\Assets\Models\ShipA\shipA_OBJ.obj_ and press the **Import OBJ** button.

1. Adjust your view so you can see the whole ship, change the viewport to display a shaded view, turn on X-Ray mode

1. **TAB** to get into edit mode and press **SHIFT + D** then **ENTER** to duplicate all of the selected faces. Then press **SPACE** and type **Flip Normals** and **ENTER** so we have faces on the inside of the ship.

1. **ALT + A** to deselect and start selecting faces to break into their own separate meshes

1. From the **File** menu select **Export - FBX** and choose your _\Assets\Models\ShipA\_ folder and give it a name of ShipAChunks

1. Back in Unity, find this model and change the scale to _1/6_ 

1. In the model's **Import Settings - Materials** tab remap to our upgraded ship material, and press **Apply**

## Ship Chunks Prefab

1. Create a new **Empty** in your Hierarchy and name it _PlayerChunks_. Drag this into your **Prefabs** folder, and delete it from the Hierarchy.

1. Open the new prefab and reset its **Transform**

1. Drag in a **ShipAChunks** model, and set the **Rotation - Y** to 180 to be consistent with the player ship model

1. Select all of the meshes inside the model (but not the model itself), and do **Add Component - Rigidbody** and **Add Component - Box Collider**.

1. On the _PlayerChunks_ object add a **UFO Explode** script. This will also work for the player. It just needs a position. You can select the ShipAChunks mesh as the position. Set the **Explosion Force** to _40_ and the **Explosion Radius** to _1_

## Explosion Particles & Sound

We already have these things on the UFO prefab, so we'll just copy them and make some adjustments.

1. Open the _UfoChunks_ prefab and in the **Inspector** scroll down to the **Audio Source**. Click on the gear icon on the top right of this component and select **Copy Component**

1. Open the _PlayerChunks_ prefab and in the **Inspector** in the **Transform** component click the gear icon again, and choose **Paste Component As New** 

1. Back in the _UfoChunks_ prefab, do the same to copy the **Particle System** component this time.

1. **Past Component As New** back in the _PlayerChunks_ prefab.

1. Open the Particle System's **Shape** settings and change the **Position - Y** to 0 to align with the center of the player ship.

1. Up in the general particle system settings change **Start Lifetime** to 4 so this will be a longer explosion in time so it's more dramatic.

1. Change the **Stop Action** to _None_, since if we destroy this, the screen is going to just go black.

## Replace the player

When the player dies, we need to replace the Player object in the scene with the PlayerChunks object. Since the Player is what has the camera, we're going to need another camera in PlayerChunks to take over giving us something to see.

1. Open the _Player_ prefab and find the _Main Camera_. Rename this to _PlayerCamera_

1. Drag this into the Prefabs folder

1. Open the _PlayerChunks_ prefab and drag a _PlayerCamera_ into it.

1. Open the _Player_ prefab and add a _Die_ script component. Set the **Chunks Prefab** to _PlayerChunks_

## Player Collision

The player now has a way to die (be replaced by a PlayerChunks object), we now want to make this happen when the player collides with something. We could later also have other things that cause a player death, like a laser blast raycast. For now, let's just do a simple collision check.  If the player collides with **anything** (even a UFO chunk), the player dies. We can change this to be more selective later.

1. Create a new **Script** component called _PlayerCollision_

1. Delete the **Start()** and **Update()** functions. And add a function that handles collision events as below

   ```cs
    private void OnCollisionEnter(Collision collision)
    {
        GetComponent<Die>().DieNow();
    }
   ```

Play it now, and feel the danger! oooohhhhh....

## Too Wimpy

We don't want the player to die for EVERY collision. Some things shouldn't damage it such as humans and destroyed UFO chunks. For this, we'll tag the things that we want to cause damage.

1. Open the UFO prefab and at the top of the **Inspector** drop down the **Tag** option and choose **Add Tag**

1. In the *Tags* list press the + button and for **Tag Name** type in _Enemy_.

1. While we're here, create another tag for **Terrain**

1. Select the _UFO_ prefab again to get out of the tag editor.

1. Now select the _Enemy_ tag for the _UFO_ prefab.

1. Open the _Assets/Terrain/Land_ prefab and select the _Terrain_ object inside it because this is what has the collider. Set the tag of this to _Terrain_

1. In the _PlayerCollision_ script, we'll now check the tag of what the player collided with. Change the collision check function

   ```cs
    private void OnCollisionEnter(Collision collision)
    {
        switch(collision.gameObject.tag)
        {
            case "Enemy":
            case "Terrain":
                GetComponent<Die>().DieNow();
                break;
            default:
                Debug.Log("Ship collision with: " + collision.gameObject.name);
                break;
        }
    }
   ```

   This means we're switching on the tag of what we collided with. If that tag is either "Enemy" or "Terrain" then the ship dies. Otherwise we just write the name of the other object to the debug log.