In our story, the humans are all distracted by a hypno app that the aliens have put onto their phones. This means they just stand in one place unaware of what's happening around them, making them easy targets for abduction.

We'll create a human prefab and to make the game different every time, we'll sprinkle these randomly around the terrain at startup. We'll make a human spawner object that creates these humans at random positions.

## Dude Model

![Dude Model](Images/21_Dude.jpg)

1. Create a _Dude_ folder in your **Assets/Models** folder
1. Download this zipped model file: [Dude Model](https://raw.githubusercontent.com/wiki/CoderDojo-Ennis/UnityDefender/Assets/Models/Dude.zip)
1. Unzip the contents of that file into your **Assets/Models/Dude** folder
1. Unity go to that folder and you'll see the model and all of his materials. You can change the materials, and these will be applied to the model.  I chose bright colors for his clothes to make him easier to spot from a distance.

# Dude Prefab

1. Drag the dude model into your **Heirarchy**
1. Drag the dude from the **Heirarchy** to your **Assets/Prefabs** folder to make a prefab. If it asks if you want Original or Variant, choose Variant.
1. Delete the dude from the **Heirarchy**

## Dude Spawner

1. Create a new empty and name it DudeSpawner
1. Convert this to a prefab by dragging it to the Prefabs folder
1. Open the prefab version and add a script to it called **DudeSpawner**
1. Create a **public int** variable called NumberOfDudes and initialize this to 1000
1. Create a **public GameObject** variable called DudePrefab. We'll set it's value in the editor to our Dude prefab.
1. Create a public float variables for: **MinX**, **MaxX**, **MinZ**, **MaxZ**. These will set to the bounds of our play area.
1. Save the script, then in the Unity editor assign the dude prefab to this script. Set the Min/Max X/Z values to the area that you want them to appear. This isn't necessarily the full size of your terrain. In my case the mountains are very high for about 100m from all sides. So I'm going to use 100 to 900 for both X and Z.
1. In the start function create a **for** loop for the number of dudes we want to create. Inside that loop, just call the function **SpawnDude()**
1. Create the private void **SpawnDude()** function
1. Within this function we need a Vector3 variable called position and assign this to a **new Vector3** object
1. Set the X and Z values of the **position** variable to a **Random.Range()** with the appropriate Min/Max values
1. Set the Y value to just 200. This is the height from which we will look down to find the ground.
1. **Instantiate** a _Dude Prefab_ with the position calculated above and **Quaternion.Identity** (no rotation)

Run the game and you should see some guys floating in the air.

## Ground the Dudes

We can pick a random X/Z position easily enough, but the tricky part is that the ground is uneven. We need a way to pick a random position on our wavy ground that has different and unpredictable Y positions. To solve this problem, we'll do a **RAYCAST**. This means after we have a random position _in the air_ above the ground and then cast an invisible ray downwards and find out where it intersects with the ground. We'll then place our human at that position.

This works the same way as what we did with the laser to detect if it hit a UFO.

![Raycast](https://answers.unity.com/storage/temp/10238-instruction-1.png)

Instead of using the position we generated above for the dude position. We'll use that as the starting point for an invisible temporary ray that we shoot at the ground. IF this hits something, then we'll position a dude at the point where it hit. This is the final code:

```cs
    private void SpawnDude()
    {
        Vector3 position = new Vector3();
        position.x = Random.Range(MinX, MaxX);
        position.z = Random.Range(MinZ, MaxZ);
        position.y = 200;

        bool isHit = Physics.Raycast(position, Vector3.down, out RaycastHit hitInfo, 300);
        if (isHit)
        {
            Instantiate(DudePrefab, hitInfo.point, Quaternion.identity);
        }
    }
```


