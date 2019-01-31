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

