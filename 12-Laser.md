The laser effect was really cool on the original Defender arcade game. So I want to do it justice by making something cool in our version.

![Laser Original](https://raw.githubusercontent.com/wiki/CoderDojo-Ennis/UnityDefender/Images/12_LaserOriginal.gif)

## Laser Prefab

1. In your Hierarchy create a new **Empty** game object and rename it to _Laser_.

1. Drag this into your **Assets/Prefabs** folder to convert it to a prefab.

1. Change the **Scale - Z** of this object to 100. The scale z is going to be the length of the laser. We'll later change this in code to make it extend exactly long enough to hit things it's pointed at.

1. Add a **Cylinder** game object to the prefab. Note that the cylinder mesh has a diameter of 1m and a height of 2m.

   ![Cylinder Size](https://raw.githubusercontent.com/wiki/CoderDojo-Ennis/UnityDefender/Images/12_CylinderSize.png)

1. Since we want to change the height later depending on how far the laser should go, it will make things easier on us if we set **Scale - Y** to 0.5

1. Set the cylinder's position to X=0, Y=0, Z=0.5. This will mean that the cylinder will have one end at the base of the prefab. When we stretch the prefab, the laser will only stretch in one direction.

1. Set the cylinder's **Rotation X** to _90_ so that it's facing in the Z direction

1. In the **Mesh Renderer** set **Light Probes** to _Off_ and **Cast Shadows** to _Off_

1. Remove the **Capsule Collider**. We'll be doing the collisions a different way.

## Laser Material

We'll make a glowing material that changes color.

![Laser Color](https://raw.githubusercontent.com/wiki/CoderDojo-Ennis/UnityDefender/Images/12_LaserColor.gif)

1. Create a _Laser_ folder in **Assets/Models**.

1. In that folder create a new **Material** and name it _Laser_

1. Drag this material onto your prefab _Laser/Cylinder_ object

1. On the material enable **Emission** and set the HDR to white with **Intensity** of about 3 to make it glow.

1. On the _Laser_ prefab's _Cylinder_ add a new **Script** component called _LaserColor_

1. This script is going to need these variables declared

   ```cs
    public float ColorChangeSpeed = 2f;
    public float Saturation = 1f;
    public float Luminance = 1f;
    public float Intensity = 5f;

    private Renderer LaserRenderer;
    private Material LaserMaterial;
   ```

1. In the **Start()** function set the renderer and material

   ```cs
        LaserRenderer = GetComponent<Renderer>();
        LaserMaterial = LaserRenderer.material;
   ```

1. In the **Update()** function calculate a new hue based on the time and the color change speed. Then use this combined with the **Saturation**,  **Luminance**, and **Intensity** values to compute a new color for the laser's **Emission Color** 

   ```cs
        float hue = (Time.time * ColorChangeSpeed) % 1f;
        Color laserColor = Color.HSVToRGB(hue, Saturation, Luminance, true);
        LaserMaterial.SetColor("_EmissionColor", laserColor * Intensity); 
   ```

## Laser Lifespan

When a laser is created, it should quickly fade away. We'll do this with a script that decreases its width and then destroys it.

1. In the _Laser_ prefab's Inspector add a new script called LaserLifespan

1. Add a public float variable for the number of seconds the laser will stay on screen, and a variable to keep track of how old the laser is.

   ```cs
   public float LifeSpan = 0.3f;
   private float Age = 0;
   ```

1. In the **Update()** function, add time to the age, and scale it down until it's time to kill it.

   ```cs
        Age += Time.deltaTime;
        if (Age >= LifeSpan)
        {
            Destroy(gameObject);
        } else
        {
            // Scale down the X, and Y, but keep the Z scale value the same
            float scale = 1 - (Age / LifeSpan);
            transform.localScale = new Vector3(scale, scale, transform.localScale.z);
        }
   ```
  
## Spawn Lasers

We want lasers to emit from the player ship's gun. In order to do this, we need a game object that indicates the position of the gun.

1. Open the _Player_ prefab and rotate it to the _Top_ view.

1. Create a new **Empty** game object and name it _Gun_. Drag this inside the _shipA_OBJ_ model because we want it to move how the ship model moves.

1. Position the object so it's at the front of the ship.

1. Switch to the _Right_ view and adjust the position to be at the end of the gun in the model

   ![Gun Placement](https://raw.githubusercontent.com/wiki/CoderDojo-Ennis/UnityDefender/Images/12_GunPlacement.png)  

1. Add a Script component to the gun and name it _PlayerShoot_

1. In that script add a variable so we can wire up which prefab to use for lasers

   ```cs
   public GameObject LaserPrefab;
   ```

1. In the **Update()** function, when the _Space_ button is pressed, create a new laser.

   ```cs
        if (Input.GetKeyDown(KeyCode.Space))
        {
            // Create a new laser at the position and rotation of the gun
            Instantiate(LaserPrefab, transform.position, transform.rotation);
        }   
   ```

1. Save the script, then back in the Unity editor select the correct _Laser_ prefab.

## Laser Sound

Your Asset/Sounds/Weapons already has some sounds for you to choose from. But if you want the authentic original Defender arcade machine laser sound, you can right-click the link below and save it to your Assets/Sounds/Weapons folder.

[Laser Sound](https://raw.githubusercontent.com/wiki/CoderDojo-Ennis/UnityDefender/Assets/Sounds/DefenderLaser.ogg)

If we wanted the sound to play for each laser blast completely, we could attach an audio source to the _Laser_ prefab and set this to **Play On Awake**. But for mine, I want to be true to the arcade version and have one laser sound disappear when a second one starts. So I'll be adding the Audio Source to the gun.

1. In the _Player_ prefab drill down to the _Gun_ object and add an **Audio Source** component.

1. For the **Audio Clip** select the shooting sound you want from your Assets. I'm going to choose the _LaserFire01_ sound

1. Make sure **Play On Awake** is _Not Checked_

1. Set the **Spatial Blend** to 3D (1)

1. Set the **Volume Rolloff** to _Linear Rolloff

1. In the _PlayerShoot_ script, add a new variable for the audio source

   ```cs
   private AudioSource LaserSound;
   ```

1. Add code to the **Start()** function to get that component

   ```cs
       LaserSound = GetComponent<AudioSource>();  
   ```

1. Add code to the **Update()** function so when you instantiate a laser prefab, you also play the sound.

   ```cs
       LaserSound.Play();
   ```
