Sadly, they have to face danger.

## Death Prefab

This will just be a simple bloody explosion that destroys itself when it completes.

1. Create an _Empty_ in the Game Scene **Heirarchy** and call it DudeDeath
1. Drag this to the **Prefabs** folder, and delete it from the heirarchy
1. Open the prefab editor for the DudeDeath
1. Add an empty inside this prefab and call it **Blood**. Set it's position to X:0, Y: 1, Z:0 so that it explodes from the middle of the dude
1. Add a **Particle System** to the _Blood_ object
1. Set the **Stop Action** to _Destroy_ so that when the explosion finishes, the explosion prefab instance goes away
1. Play around with the particle system values. But this is what I'm going to try:
* Duration: 1
* Start Lifetime: 1
* Shape: Sphere
* Rate Over Time: 100
* Material: Particle default
* Start Color: Red


## Not Invincible

1. Open the Dude prefab and add a **Die** script.
1. Set the **Chunks Prefab** to our _DudeDeath_ prefab
1. Add a **Box Collider** component to the dude, so that the raycast can see him
1. Position/Size the green collider box so that it just fits our guy. It's best to do this in ISO view mode looking straight on from the various directions rather than trying to do it in a 3D perspective view.

I'll look the other way and trust you aren't going to intentionally shoot some of your dudes now.

