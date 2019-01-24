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

2. Re-adjust your ship's position or camera position so that you're getting a good look at the ship in the game window.

## Texture


-----



At least we're seeing different shaded of color. The dome is green and the body is grey with some lines on it. This color is coming from the **Diffuse** map, or what Unity refers to as the **Albedo** map.

If you expand the Ufo model by clicking on the triangle on it's right side you'll see the model contains 4 meshes and two materials.

![UFO Materials](https://raw.githubusercontent.com/wiki/CoderDojo-Ennis/UnityDefender/Images/03_UfoMaterials.jpg)

Click on the first material and look in the inspector. You'll see a preview ball of that material, and you'll see the **albedo** has already been set to one of the texture images.

If you look in the Ufo asset folder you'll see there are 6 images.

![UFO Textures](https://raw.githubusercontent.com/wiki/CoderDojo-Ennis/UnityDefender/Images/03_UfoTextureThumbs.jpg)

Two of these images are albedo (diffuse) and are already in use. We need to apply the other 4 ourselves. The first material _Ufo_Texture_ is actually going to use 3 more images!  The 2nd material _Ufo_Texture2_ only needs one more image.  Looking at the first texture _Ufo_Texture_:

1. Right-click the material and select "Extract From Prefab". This will give us a copy that we can edit. When asked for a folder, just pick the one we're already in.

1. Do the same for the 2nd material, then we can close up the ufo model by clicking the triangle on it again.

1. Select the _UFO_texture_

1. Drag the _ufo_normal_ iamge into the **Normal Map** value in the inspector.  It will show a warning that this is not imported properly, and there's a **Fix Now** button. The **Normal Map** is a special type of image that encodes the angle that light will bounce off this part of the model. This makes a flat low poly mesh seem to have much higher resolution. It adds grooves and bumps. There's a number next to the image which is usually 1. You can play with this to adjust how much of a bump effect you want. I'm going to go with _0.6_.

1. Drag the _ufo_spec_ texture onto the **Metallic** texture map box. And set the **Smoothness** to about _0.5_. The _Specular_ map indicates what part of the material should be shiny, and what parts should be dull.

1. Click the checkbox next to **Emmission**. This means that part of our material are going to emit light. Drag the _ufo_diffuse_glow_ image onto the **Emmission Color**. And for **Global Illumination** choose _Realtime_.

Now let's work on the 2nd texture.

1. Select _UFO_texture2_

1. Enable Emmission and drag in our _ufo2_diffuse_glow_ iamge.

That's all that's needed on that one. It's looking a lot better. But the dome still isn't transparent.  If you select the first texture again, in the inspector change the **Rendering Mode** to _Transparent_. This makes the dome somewhat transparent, but it also messes up the body. It's like we can see thru the metal. We need a separate material for the glass and metal. 

1. Select _UFO_texture_ in assets and press **CTRL+D** to duplicate it. Press F2 and rename this to _UFO_Glass_.

1. Select the other texture and change it back from Transparent to Opaque. This will be our metal texture.

1. In the UFO in your scene, in the **Mesh Renderer** area, expand the **Materials** and change **Element 0** to our _UFO_Glass_ Material.

Much better!

![UFO Textured](https://raw.githubusercontent.com/wiki/CoderDojo-Ennis/UnityDefender/Images/03_UfoTextured.jpg)
