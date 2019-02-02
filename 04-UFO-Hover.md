In this step we'll create a UFO prefab that contains our model and give it some animation.

![Hover & Spin](https://raw.githubusercontent.com/wiki/CoderDojo-Ennis/UnityDefender/Images/03_UfoSpin.gif)

## Create A UFO Prefab

1. In the Assets folder create a _Prefabs_ folder

1. From the top menu select **Game Object - Create Empty". This will create a new GameObject in your hierarchy. Rename this to _UFO_

1. Set it's **Transform - Position** X, Y, and Z values all to _0_

1. Drag your _Low_Poly_UFO_ model inside this empty game object, and then set its **Transform - Position** to all _0_ as well.

1. Drag your _UFO_ object from the Hierarchy to the Assets/Prefabs folder. This will convert it to a prefab.

1. Double-click the prefab to go into prefab editing mode. You should now have a blue background, and just your UFO in the scene window.

The reason we created the outer empty game object is because this is going to represent the logical position of the object, but we also want to make different adjustments to just the mesh. By having the mesh as an inner object we can apply visual transformations without altering the logical position of the UFO in the game world.

## Make It Hover

We want the mesh to move up and down slightly to seem that it's levitating. To do this, we'll add a simple script. We get to write some code now. Woot!!

1. With the inner _Low_poly_UFO_ model selected within our prefab, in the inspector press **Add Component**, click **New Script** and type in _UfoHoverScript_

1. Double click the script name to go to your code editor tool.

1. We'll need a variable to set how far up and down it will move. We'll call this HoverHeight. This will be in meters. And we'll need a variable for how quickly it moves up and down. Call this HoverSpeed, this will be in cycles per second. These will both be _float_ values.  So above the Start() function we want these two lines:

   ```c#
    public float HoverHeight = 1;
    public float HoverSpeed = 1;
   ```

I don't know what the values should be yet, I'm just guessing 1 will be reasonable for both.

The movement I want is like a boat floating on invisible waves. The math sine wave function generates this sort of values on the output when increasing numbers are used for input.

![Sin](https://betterexplained.com/wp-content/uploads/2016/12/circle-two-sine-waves.gif)

The number inside the sin() determines the frequency, and the number you multiply it by determines the height of the wave. So let's make our Update function look like this

   ```c#
    void Update()
    {
        float y = Mathf.Sin(Time.time * HoverSpeed) * HoverHeight;
        transform.localPosition = new Vector3(transform.localPosition.x, y, transform.localPosition.z); 
    }
   ```

## Make It Spin

In addition to hovering, I'd also like the UFO to spin.  Let's make a separate script for this.

1. Select the prefab's mesh object, and create a new script called _UfoSpinScript_.

1. We'll need a new float variable for SpinSpeed. This will be in degrees per second, so I'll guess 360.

1. In the update function we'll just rotate a bit based on how much time has passed. The script should now look like this

   ```c#
    public float SpinSpeed = 360;

    // Update is called once per frame
    void Update()
    {
        transform.Rotate(0, SpinSpeed * Time.deltaTime, 0);
    }
   ```

## Optional Change

Instead of spinning the entire UFO, you could choose to just spin the _body_ portion (excluding the cockpit so the aliens don't get dizzy). If you want to do that, then remove the UfoSpin script from the ufo model, and instead expand the model and apply the script to the ufo body only. If you do this, you'll find the model isn't perfectly centered and things look a bit off. You can get around this by selecting the cockpit and setting the x and z scale values both to 1.2
