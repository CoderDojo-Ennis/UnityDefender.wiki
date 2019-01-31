In this step we'll force the player to stay in the playfield.

## Top Boundary

Make an invisible wall for the top.

1. In the **Assets/Terrain** folder open the _Land_ prefab.

1. Create a new **Empty** object and call it _Ceiling_

1. Position this exactly in the center of your terrain at 200m high. For me, this means the **Transform - Position** is X=500, Y=200, Z=500

1. Scale the ceiling so X and Z are both 1000

1. Add a **Box Collider** component

We originally said we'd limit the player to 200m altitude. While playing the game and watching the position, I'm finding this very restrictive. I'd like to double this to 400m.  I could just make my border mountains taller to prevent flying over them, but I think I'll try adding invisible barriers on the sides the same as our ceiling.

## Raise the Roof

![Raise the Roof](https://raw.githubusercontent.com/wiki/CoderDojo-Ennis/UnityDefender/Images/17_RaiseTheRoof.webp)

1. Edit the **Ceiling** object created above and move it up to 400

1. Open the _Boundary Wall_ prefab and in its box collider change the **Center - Y** to _0.5_ and the **Size - Y** to _2_. By doing this we're setting the collider to two times as tall as the mesh. It should look like this

![Wall Collider](https://raw.githubusercontent.com/wiki/CoderDojo-Ennis/UnityDefender/Images/17_WallColliders.png)

Because the walls are a prefab, this will be applied to all 4 walls in our scene. If you look at your _Land_ prefab, the ceiling collider and the wall colliders should hopefully meet up

![Land Colliders](https://raw.githubusercontent.com/wiki/CoderDojo-Ennis/UnityDefender/Images/17_LandColliders.png)

## How High Are We?

![How High](https://raw.githubusercontent.com/wiki/CoderDojo-Ennis/UnityDefender/Images/17_HowHigh.webp)

It would be nice to have an altitude indicator. We can also later add other UI elements like a mini-map, scoring, ammo, and fuel. It's good to plan ahead.  We also want to keep in mind split-screen. So let's make a HUD (Heads Up Display) prefab that we can attach to each player's view.



