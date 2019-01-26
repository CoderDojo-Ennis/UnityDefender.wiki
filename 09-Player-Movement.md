We'll now add user input so we can fly our ship around. For this we're going to need to know some stuff about **Vectors!**

## What's A Vector?

[![Vector!](http://img.youtube.com/vi/bOIe0DIMbI8/0.jpg)](https://www.youtube.com/watch?v=bOIe0DIMbI8 "Vector!")

When making a 3D game, we work with a type of vector called Vector3. This us just a variable that holds 3 float values for X, Y, and Z. A Vector3 can be used for different things. It can be a position, a movement direction and amount, a scale.

![Vector Transform](https://raw.githubusercontent.com/wiki/CoderDojo-Ennis/UnityDefender/Images/09_VectorTransform.png)

Rotations can also be stored in a Vector3. Working with 3D rotations as **Quaternions** solves problems with Vector3 rotations, but we won't worry about that for now.

![Vector Rotation](https://raw.githubusercontent.com/wiki/CoderDojo-Ennis/UnityDefender/Images/09_VectorRotation2.png)

## What's A Transform?

The combination of all of these types of Vectors is called a **Transform**. This transform represents where the object is **in relation to its parent object**: which way it's rotated, and if it's squished or stretched in any way. 

![Transform](https://raw.githubusercontent.com/wiki/CoderDojo-Ennis/UnityDefender/Images/09_Transform.png)

Game Object Transforms are combined with the parent object's transform all the way up the Hierarchy to the world's root transform. All of these transforms mixed together determine where the object is **in the world**: which way it's rotated, and if it's squished or stretched in any way. 

---

![Vector Transform](https://raw.githubusercontent.com/wiki/CoderDojo-Ennis/UnityDefender/Images/09_VectorTransform.png)