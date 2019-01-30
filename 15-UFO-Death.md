When a UFO is shot, we will hide it's current meshes and replace them with separate UFO chunks that will be shot off in different directions. We'll also add a particle effect for the explosion.

![Ufo Death](https://raw.githubusercontent.com/wiki/CoderDojo-Ennis/UnityDefender/Images/15_UfoDeath.gif)

## UFO Chunks

1. Start up Blender and delete the cube that it shows by default.

1. From the menu choose **File - Import - WaveFront (obj)** since our UFO is an obj file. Choose the _Low_poly_UFO.obj_ file from your **Assets/Models/Ufo** folder

1. If your laptop has a number pad on the right, then press the _._ key there to move the view to show the UFO. Otherwise, with your mouse in the main 3D area press the _Space Bar_ to bring up the tool menu. Type in _View Selected_ and press _Enter_. This should show the UFO with no material applied.

1. Press the button indicated below to see the materials applied

   ![Shaded](https://raw.githubusercontent.com/wiki/CoderDojo-Ennis/UnityDefender/Images/15_ShadedView.jpg)

1. Four buttons to the left of that one turn on the _X-Ray mode_. It says **Show whole scene transparent** when you hover over it. This will allow us to select both sides of the UFO at once.

1. In the **Shading** menu to the right of these buttons, check the option for **Backface Culling**. This will make Blender look the same as Unity, where you can't see the back-sides of the faces. This is usually  good thing, but once we start breaking up the ship, we'll be able to see the inside of it, and if we don't create inside faces, then the UFO will just become transparent when you look inside.

1. In the Hierchy/Scene Collection window select the _UFO_cockpit_ mesh. We're going to start breaking this up.

1. With the mouse in the 3D area press _TAB_ to enter edit mode. If the faces are selected they'll be yellow. 

1. We want all of the faces selected so press _A_. Then press _SHIFT + D_ and then _ENTER_ to duplicate all of these faces. Press _SPACE_ and type in _Flip Normals_ to find that command, and then press _ENTER_. This will give us inside faces that are facing the opposite direction.

1. We want to un-select them so press _ALT + A_. Press **C** for the Circle Select tool and drag over the mesh to select about a third of the faces. Once you're happy press ENTER or Right-Click to finish the selection.

1. Press **P** for the Separate tool and choose **Selection**. This will move these faces to a separate mesh.

1. Repeat the above for as many pieces as you want for the cockpit. I'm breaking mine into 3 pieces.

1. Press **TAB** to exit edit mode for the cockpit mesh, and repeat the above process for the _UFO_body_ mesh. 

1. In the Hierarchy view toggle the visibility so you only see one mesh at a time. For each one, decide if any faces should be deleted. Some of the bits could have been vaporized in the explosion.

1. Delete the Camera and the Light from the Scene Collection / Hierarchy

1. Choose **File - Export - FBX**. FBX is the most common format for games. Browse to your **Assets/Models/Ufo** folder and name the file _UfoChunks.fbx_.  Press the **Export FBX** button in the top right to finish.

1. Back in Unity find the UfoChunks model and in the Inspector change the **Scale Factor** to _1/6_ to be consistent with the unbroken UFO model.

1. In the import settings swtich to the Materials tab and we'll assign our upgraded materials to this model. For **UFO_texture** choose _UFO_Glass_ and for **UFO_texture2** choose _UFO_Texture_

## Chunks Prefab

1. Drag the _UfoChunks_ model from your Assets folder into the Hierarchy. Then drag it from there into your **Assets/Prefabs** folder and when asked, choose **Original Prefab**.

1. Open the prefab editor for this new prefab.

1. For each of the meshes inside, add a **Rigidbody** component (with default settings, we _do_ want gravity to affect these). Set the **Mass** to .001 for these so they don't end up pushing other things around.

1. For each of the meshes inside add a **Box Collider** component. We don't need to be too fussy with these colliders

## Fly Apart

1. On the _UfoChunks_ prefab object add a new **Empty** called _ExplosionPosition_ and move this to the center of the UFO

1. On the _UfoChunks_ prefab object add a new script called _UfoExplode_

1. Add a pubic GameObject variable for the _ExplosionPosition_. Save the script, and assign this in the Unity editor to the position you created above.

1. Add these other fields to the _UfoExplode_ script:

   ```cs
    public float ExplosionForce = 1f;
    public float ExplisionRadius = 0.1f;
   ```

1. In the **Start()** function add code to apply an explosive force separately to each of the chunks from our explosion position

   ```cs
        foreach(var chunk in GetComponentsInChildren<Rigidbody>())
        {
            chunk.AddExplosionForce(ExplosionForce, ExplosionPosition.transform.position, ExplisionRadius);
        }
   ```

## Particle System

1. On the _UfoChunks_ prefab object add a **Particle System** component.

1. Set the **Shape** to _Sphere_ and move the position y of the shape up to 4 so that it's in the center of the UFO.

1. In the **Renderer** settings change the material to _Default-Particle_

1. Set the following values on your particle system:
   Duration = 0.2
   Looping = off
   Start Lifetime = 1
   Start Speed = 20
   Stop Action = Destroy

   Emission - Rate Over Time = 1000
   Shape - Radius = 0.001
   Shape - Radius Thickness = 0
   Color Over Lifetime = Gradient going from orange to red to grey
   Size Over Lifetime = Ramp down

When the particle system finishes, it will delete the entire _UfoChunks_ prefab for us. So nothing more to clean up.

## Die UFO!

1. Open the _UFO_ prefab add add a new script component called _Die_

1. Open this script and add a new public GameObject variable named ChunksPrefab

1. Save the script and in the Unity editor set this to our _UfoChunks_ prefab

1. Add a function to the script that when called will delete this game object, and create the chunks prefab in its place

   ```cs
    public void DieNow()
    {
        Destroy(gameObject);
        Instantiate(ChunksPrefab, this.transform.position, this.transform.rotation);
    }
   ```

1. Open the _Player_ prefab's _Gun_ component's _PlayerShoot_ script.

1. Inside the **if(hitSomething) { }** code block add code to make the thing we hit die **IF** it has a Die script attached to it.

   ```cs
        // Does the thing we hit have a Die script?
        var dieScript = hitInfo.transform.GetComponent<Die>();
        if (dieScript != null)
        {
            dieScript.DieNow();
        }
   ```

## Too Much Power!

Oops. We can destroy the mothership in one shot. This is because it's a variant of a UFO which now has a Die script.

1. Open the _Mothership_ prefab and remove the _Die (Script)_ component (disabling the checkbox isn't good enough)

## Explosion Sound

Our _UfoChunks_ prefab needs an **Audio Source** with an explosion sound in it. Choose from one of the included sounds, or add your own.

1. Select the clip you want

1. Change the **Spatial Blend** to _3D_

1. Change the **Volume Rolloff** to _Linear_, and the **Max Distance** to 200

## Player Ship and UFO Sounds

While we're on the subject of sounds, now would be a good time to add engine sounds to the player's ship and the UFO.

1. Open your **Assets/Sounds/Engines** folder and preview the sounds. Decide which you want for the UFO and which you want for the Player Ship. I'm using _warp engine engage_0_ and _enginehum_

1. Open the _Player_ prefab and add an **Audio Source** component. Select the AudioClip you've chosen.

1. Turn on **Loop** so it keeps playing. For the player ship, leave Spatial Blend at 2D since we're in the ship.

1. Repeat the above for the UFO prefab, but set the **Spatial Blend** to 3D so we can hear which direction the UFO is. Set the **Volume Rolloff** to _Linear_ and the **Max Distance** to 100
