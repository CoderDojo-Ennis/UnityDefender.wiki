In this step we'll create the world boundaries and a stylized mountainous terrain.

We want a limited play area that is a 1km square. The player will be limited to going 100m high. We will create boundary objects as a guide and then use mountains as a better looking boundary.

# Prepare our Land prefab

1. In your Unity Project Assets create a folder for _Terrain_. Once we generate some terrain data, we'll move it in here to keep it organized.

1. In the Heirarchy panel drop down the **Create** menu and select **Create Empty**. Name this object _Land_. It will contain our bounding boxes and our mountainous terrain. Make sure the transform position is all 0's.

1. Drop this _Land_ item into the **Assets - Terrain** folder to convert it to a prefab. We can then use the prefab editor to edit the terrain items in isolation. Double-click the Land item in the Project Assets folder (not the Hierarchy) to edit the land in prefab mode.

# Add some boundaries

1. When in the _Land_ prefab editor, select **Game Object - 3D Object - Cube** and name it _BoundaryWall_

1. Drag the _BoundaryWall_ into the **Assets - Terrain** folder to make this be a sub-prefab.

1. Double-click the BoudaryWall prefab to set the common properties for all of the walls. Set the Scale X value to 1000. this is because our playfield is 1km long.  Set the Scale Y value to 100. This will be a guide to how high the player is allowed to fly. You can leave the Scale Z value as 1.

1. Double-click on the _Land_ prefab again. This should now contain our resized border wall.

1. Click on our one _BoundaryWall_ instance. It's position is based at the center of the cuboid, but we want to move it so that the wall extends from 0 to 1000 in the game world rather than -500 to 500. So change it's Transform X to 500

1. Drag in another _BoundaryWall_ prefab and set it's **Transform Position** to X=500, Z=1000

1. Drag in another _BoundaryWall_ and set it's **Rotation - Y** to 90 and **Transform Position - Z** to 500

1. Drag in the final _BoundaryWall_ and set it's **Rotation - Y** to 90 and **Transform Position** to X = 1000, Z=500





