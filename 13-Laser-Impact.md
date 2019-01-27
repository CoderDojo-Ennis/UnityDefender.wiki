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

