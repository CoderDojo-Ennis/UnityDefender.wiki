![Mothership](https://raw.githubusercontent.com/wiki/CoderDojo-Ennis/UnityDefender/Images/14_Mothership.jpg)

Once the humans have been abducted, the UFOs will return them to the mothership. This should be a giant ship ominously hovering above the game area.  It'll be a **Variant** of the _UFO_, but with some differences.

1. In **Assets/Prefabs** rigth-click the _UFO_ and choose **Create - Prefab Variant** and name this Mothership

1. Open the prefab editor for the _Mothership_ prefab

1. Set the **Scale - X and Z** to 100 and **Scale - Y** to 70 to squish it a bit

1. Select the _Low_poly_UFO_ model inside it and change the **Hover Height** to 0. This ship should be very stable.

1. Change the Spin Speed to 3. Moving slower helps with the effect that it's HUGE.

1. To prevent the shadow of the mothership completely blacking out the playfield, expand the _UFO_Body_ mesh and in the **Mesh Renderer** settings change **Cast Shadows** to _Off_. Do the same for the _UFO_cockpit_ mesh.

1. Exit the prefab editor and back in the Scene view, drag a _Mothership_ prefab onto your scene.

1. Set it's position to be at the center of the playfield, and 300m high.  So **Postion** is X=500, Y=300, Z=500 

This huge ship in the sky will give us another point of reference to help us navigate. We'll assume it has a shield so that we can't damage it with our little laser.