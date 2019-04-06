Currently our laser is just a long cylinder with a fixed length. If we happen to shoot a UFO, it will just pass right through the other side.

![Laser Through](https://raw.githubusercontent.com/wiki/CoderDojo-Ennis/UnityDefender/Images/13_LaserThrough.jpg)

# Raycast

Just before we fire a laser, we'll do a **Raycast** operation. This sends out an invisible ray at a given point and direction, and gives us information about what that ray would have hit, and where it hit. We'll limit the distance the ray can go to 1000 since that's the size of our world.

1. In the **PlayerShoot** script add a variable for the maximum laser length

   ```cs
    public float MaxDistance = 1000;
   ```

1. Just before Instantiating the new laser, add code to do the raycast and get the distance to what was hit. When creating the laser, store this in a variable so we can work with it. And then set the length of the laser. Our **Update()** function should now look like this

   ```cs
        if (Input.GetKeyDown(KeyCode.Space))
        {
            // Did we hit anything?
            float laserLength = MaxDistance;
            Ray ray = new Ray(transform.position, transform.TransformDirection(Vector3.forward));
            bool hitSomething = Physics.Raycast(ray, out RaycastHit hitInfo, MaxDistance);
            if (hitSomething)
            {
                laserLength = hitInfo.distance;
            }

            // Create a new laser at the position and rotation of the gun
            GameObject laser = Instantiate(LaserPrefab, transform.position, transform.rotation);

            // Set the length of the laser
            laser.transform.localScale = new Vector3(1, 1, laserLength);

            LaserSound.Play();
        }   
   ```

That's better:

![Laser Length](https://raw.githubusercontent.com/wiki/CoderDojo-Ennis/UnityDefender/Images/13_LaserLength.jpg)

## Particles

If we hit a UFO it will eventually explode. But I think no matter what we hit (ground, mothership shield, etc.), we should have a particle effect at the point of impact. We'll need a new prefab for that.

1. In the **Hierarchy** create a new **Empty** and name it _LaserImpact_

1. Drag this to the prefabs folder to convert it to a prefab.

1. Open it in the prefab editor

1. Reset the transform

1. Add a **Particle System** component to it

   At this point you can create whatever particle effect you like. It could be smoke, fire, sparks. Below I'm going to create a pixely sparks kind of effect, with the same changing colours as the laser.

1. In the particle system expand the **Renderer** section and change the **Material** to _Laser_

1. To make the particles change color, add the _LaserColor_ script to this prefab object

1. The particles should go in all directions, so in the **Particle System** expand the **Shape** settings and change the **Shape** value to _Sphere_ and set the **Radius** and **Radius Thickness** both to _0.001_. 

1. We want a lot of particles all in one burst. So expand the **Emission** settings and change **Rate Over Time** to _1000_. That means if the system is active for a second, it will create 1000 particles. Our system won't be active that long.

1. At the top of the particle system settings change the **Duration** to 0.1. This is how many seconds it will create particles.

1. Change the **Start Lifetime** to _0.3_. This is the number of seconds a particle will live.

1. Make sure **Looping** is not checked. We want a single burst of particles, and then the system to go away.

1. Set **Start Speed** to 30. We want the particles to fly off quickly.

1. I think the particles should shrink away rather than just disappear. So turn on the **Size Over Lifetime** and change the shape to a downward ramp.

1. To make the particle system disappear after it's finished playing, change it's **Stop Action** to _Destroy_

1. Switch to your _Player_ prefab, select the _Gun_ object, and open the _PlayerShoot_ script.

1. We'll need a variable for the type of particles to create when there's a hit.

   ```cs
    public GameObject LaserImpactPrefab;
   ```
1. In the **Update()** function inside the check where it knows we've _hitSomething_, add code to create an impact particle system at that point. The rotation doesn't matter, so we'll use the generic rotation called _Quaternion.Identity_

   ```cs
        // Create a particle effect
        Instantiate(LaserImpactPrefab, hitInfo.point, Quaternion.identity);
   ```

1. Back in Unity in the prefab's _Gun_ object, drag your _LaserImpact_ prefab into the gun's **Player Impact Prefab** variable.

**Freakin' Awesome!**

![Laser Impact](https://raw.githubusercontent.com/wiki/CoderDojo-Ennis/UnityDefender/Images/13_LaserImpact.gif)
