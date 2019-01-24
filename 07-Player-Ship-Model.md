Now that our camera is looking really slick, let's bring in the most prominent element on the screen - the player's ship. Like the UFO model, this free model also game from [TuboSquid](https://www.turbosquid.com/FullPreview/Index.cfm/ID/531813). You don't need to download and uncompress it. I've already included it in the assets folder.

## Try it out

If you look in **Assets/Models/ShipA** and drag the _shipA_OBJ_ model into your scene in front of your camera, you can see what it looks like.

![Ship Preview](https://raw.githubusercontent.com/wiki/CoderDojo-Ennis/UnityDefender/Images/07_ImportedShip.jpg)

It looks really flat and dull compared to the other elements. Let's fix it!

## Challenge!

See if you can remember what was needed to get the UFO model looking good. Try it yourself, then go thru the steps below to see if you forgot anything.

## Scale

The ship is way too big compared to the UFO.

1. Select the _shipA_OBJ_ model (not the document of the same name) and in the **Inspector** change the model's **Scale Factor** to _1/6_ and **Apply** the change.

1. Re-adjust your ship's position or camera position so that you're getting a good look at the ship in the game window.

## Texture

1. To make the texture editable, expand the ship model in your assets folder by pressing the triangle on the right side. Then right-click on _shipA_mat_ and choose **Extract From Prefab** and just accept the same folder you're already in.

1. Select the now extracted _shipA_mat_ object in assets and you'll see in the **Inspector** that the **Albedo** (Diffuse) color map is already set-up by default. That's how the ship is getting different colors. This model comes with 3 additional texure maps: **Illumination** (Emission), **Normal**, and **Specular**

1. In the material's *Emission** settings click the checkbox to enable emission. For **Global Illumination** choose _Realtime_

1. Drag the _shipA_1024_I_ image into the **Emission - Color**. This is used for the inside of the engines. These should now appear bright white.

1. To make them glow, click on the **Emission - HDR** and set the **Intensity** to about _4_. You can also experiment with the color here.

1. Drag the normal map into the textures Normal Map box. Click the button that says **Fix** this image so that it's imported as a normal map.

1. Drag the **Specular** (shinyness) map onto the texture's **Metallic** map box, and set the Smoothness to about 0.5.

Here's a comparison of how it looked originally, and with our upgraded texture maps:

![Ship Before](https://raw.githubusercontent.com/wiki/CoderDojo-Ennis/UnityDefender/Images/07_ShipBefore.gif)
![Ship After](https://raw.githubusercontent.com/wiki/CoderDojo-Ennis/UnityDefender/Images/07_Ship_After.gif)