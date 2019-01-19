Rather than this being a _Prototype_ game, we're doing what's called a _Vertical Slice_. That means even though the game isn't complete, we want to show people something that looks awesome (often so they'll give us more money to finish it, or just to build hype).

Post Processing means applying photoshop like image processing effects on every frame that's drawn before it's displayed on the screen.

## Bloom

The bloom effect makes bright areas of the scene seem to glow. 

![Bloom](https://raw.githubusercontent.com/wiki/CoderDojo-Ennis/UnityDefender/Images/06_Bloom.gif)

This is especially useful in a scene like this where there is fog since the light seems to be bouncing through the fog. Since this is our first effect, we'll have to set-up our post processing stack.

1. On the camera, add another component **Post Processing Volume**

1. Click the **Is Global** checkbox

1. The **Profile** value is _None_, we need to create a new profile by pressing the **New** button.

1. Just below that is an **Add Effect** button. Press this and choose **Unity - Bloom**

1. Set the **Intensity** to 4. This is how much glow there will be.

1. Set and the **Threshold** to 1. This is how bright something has to be before it starts glowing.

   But... Nothing's glowing?  That's because there's not anything in the scene bright enough. We need to edit the UFO textures to make the lights extra bright.

1. In your **Assets** find UFO_texture2. This includes the green ring around the ufo.

1. In the inspector for **Emission - Color** click on the white box that say HDR.

1. In the color selector there's an **Intensity**. This will determine how bright the emissive parts will be, therefore how much they'll glow. Set this to 3.

1. Do the same for the UFO_texture for the other lights. Note that you can also change the color of the glow here. I've set mine to purple.

## Vignette

We could add lots of different effects, but I just want to add one more for now. Vignette. This is a darkening of the corners of the image. 

![Vignette](https://raw.githubusercontent.com/wiki/CoderDojo-Ennis/UnityDefender/Images/06_Vignette.gif)

1. Under the bloom settings press the button to add another effect and choose **Unity - Vignette**

1. Activate Intensity and set to 0.4