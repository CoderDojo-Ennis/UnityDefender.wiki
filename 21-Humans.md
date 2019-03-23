In our story, the humans are all distracted by a hypno app that the aliens have put onto their phones. This means they just stand in one place unaware of what's happening around them, making them easy targets for abduction.

We'll create a human prefab and to make the game different every time, we'll sprinkle these randomly around the terrain at startup. We'll make a human spawner object that creates these humans at random positions.

We can pick a random X/Z position easily enough, but the tricky part is that the ground is uneven. We need a way to pick a random position on our wavy ground that has different and unpredictable Y positions. To solve this problem, we'll do a **RAYCAST**. This means we'll pick a random position _in the air_ above the ground and then cast an invisible ray downwards and find out where it intersects with the ground. We'll then place our human at that position.

![Raycast](https://answers.unity.com/storage/temp/10238-instruction-1.png)