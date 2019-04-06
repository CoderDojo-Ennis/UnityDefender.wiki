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
1. 



## Spawning

We can pick a random X/Z position easily enough, but the tricky part is that the ground is uneven. We need a way to pick a random position on our wavy ground that has different and unpredictable Y positions. To solve this problem, we'll do a **RAYCAST**. This means we'll pick a random position _in the air_ above the ground and then cast an invisible ray downwards and find out where it intersects with the ground. We'll then place our human at that position.

![Raycast](https://answers.unity.com/storage/temp/10238-instruction-1.png)

## Dude Spawner
1. Create a new empty and name it DudeSpawner
1. Convert this to a prefab by dragging it to the Prefabs folder
1. Open the prefab version and add a script to it called **DudeSpawner**
1. Create a **public int** variable called NumberOfDudes and initialize this to 10
1. Create a **public GameObject** variable called DudePrefab. We'll set it's value in the editor to our Dude prefab.
1. In the start function create a **for** loop for the number of dudes we want to create

todo:
* create x/y ranges
* human prefab first
* spawn ufos (first?) 


