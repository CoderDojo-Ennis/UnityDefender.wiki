In this step we'll create the world boundaries and a stylized mountainous terrain.

We want a limited play area that is a 1km square. The player will be limited to going 100m high. We will create boundary objects as a guide and then use mountains as a better looking boundary.

# Prepare our Land prefab

1. In your Unity Project Assets create a folder for _Terrain_. Once we generate some terrain data, we'll move it in here to keep it organized.

1. In the Heirarchy panel drop down the **Create** menu and select **Create Empty**. Name this object _Land_. It will contain our bounding boxes and our mountainous terrain. Make sure the transform position is all 0's.

1. Drop this _Land_ item into the **Assets - Terrain** folder to convert it to a prefab. We can then use the prefab editor to edit the terrain items in isolation. Double-click the Land item in the Project Assets folder (not the Hierarchy) to edit the land in prefab mode.

# Add some boundaries

1. When in the _Land_ prefab editor, select **Game Object - 3D Object - Cube** and name it _BoundaryWall_

1. Drag the _BoundaryWall_ into the **Assets - Terrain** folder to make this be a sub-prefab.

1. Double-click the BoudaryWall prefab to set the common properties for all of the walls. Set the Scale X value to 1000. this is because our playfield is 1km long.  Set the Scale Y value to 200. This will be a guide to how high the player is allowed to fly (100m above sea level, and 100m below). You can leave the Scale Z value as 1.

1. Double-click on the _Land_ prefab again. This should now contain our resized border wall.

1. Click on our one _BoundaryWall_ instance. It's position is based at the center of the cuboid, but we want to move it so that the wall extends from 0 to 1000 in the game world rather than -500 to 500. So change it's Transform X to 500

1. Drag in another _BoundaryWall_ prefab and set it's **Transform Position** to X=500, Z=1000

1. Drag in another _BoundaryWall_ and set it's **Rotation - Y** to 90 and **Transform Position - Z** to 500

1. Drag in the final _BoundaryWall_ and set it's **Rotation - Y** to 90 and **Transform Position** to X = 1000, Z=500

We should now have something like this:

   ![Walls Prefab](Images/02_Walls.jpg)

# Fill in the terrain
We want to fill the area inside our walls with a terrain now.

1. While still in the _Land_ prefab editor select **Game Object - 3D Object - Terrain** which will create a terrain mesh that partially fills in our area. It should look like this:

   ![Terrain 1](Images/02_Terrain1.jpg)

1. Select the Terrain object an in the **Inspector** window there are **Terrain** tools we're going to use.

1. You can see that the terrain is too small to fill our area. Click the **Gear** icon in the Terrain editor. Scroll down to the **Mesh Resolution (On Terrain)** options and change the **Terrain Width** and **Terrain Height** values from 500 to 1000.

1. Clean up: In the Assets folder, a new Terrain data object have been created by our above actions. Drag this into the **Assets - Terrain** folder just to keep things organized

# Move the Camera
1. Leave the prefab editor, and in the Hierarchy select the _Main Camera_.

1. Position this in the center of our world, but 100m high. So the **Transform - Position** should be X=500, Y=100, Z=500. This is the highest point that our player ship can go, so we want to make sure things look good from this perspective.

# Draw some border mountains
1. With the first Terrain object selected, in the Inspector window's Terrain editor change the paintbrush tool dropdown to Raise or Lower Terrain.

1. Select the first brush image that looks like a blurry small white circle. Slide the **Brush Size** up to about 250 and set the Opacity to 50.

1. use the paintbrush tool with the left mouse button just along the walls to bring up the land up so that the walls are no longer visible. We are using these walls as a guide to get our mountains to the correct height. 

   ![Mountains](Images/02_Mountains1.jpg)

1. You'll have to rotate the scene view around to make sure all of the walls have been obscured by mountains.

1. It should now look like a very poorly made pie crust. mmmm... pie...

   ![Mountains](Images/02_Mountains2.jpg)

# Draw some hills
1. To make the playfield area more interesting, use the same raise/lower tools to create some hills in the level. You should probably keep these within our 100m high limit. Try experimenting with different brush shapes and sizes. I don't want sharp edges in mine, so I'll stick with the soft brush.

   ![Mountains](Images/02_Mountains3.jpg)

And your Game Window should now look something like this:

   ![Mountains](Images/02_Mountains4.jpg)

