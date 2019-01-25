In this step we'll create a player prefab. We will be making this a multi-player game, so having a prefab means we can add other copies later. But even if we weren't going to need another, we should still get in the habit of making a prefab for everything.

The other pattern that keeps coming up is that we need an empty game object that contains the model. We can't apply the movements directly on the model without running into problems later.

## Create A Player Prefab

1. In the Hierarchy create a new **Empty** and reset its **Transform**. Rename this to _Player_.

1. Drag your ship model in in the Hierarchy to be inside the Player game object.

1. Drag the _Main Camera_ game object inside the Player game object. This will tie the camera to the player movements.

1. Drag your _Player_ object from the Hierarchy into your **Assets/Prefabs** folder to convert it into a Prefab.

## Position the Elements

The prefab contains all of the elements we need for now: a ship model, and a camera. Now we need to position these correctly.

1. Double-click on the ship prefab in the **Assets/Prefab** folder --OR-- In the Hierarchy click the arrow on the right side of the player game object. Either of these will take you to the prefab editor.

1. In the prefab editor's Scene view make sure you are looking from the _Top_ view.

![Top View](https://raw.githubusercontent.com/wiki/CoderDojo-Ennis/UnityDefender/Images/08_TopView.png)

1. Reset the **Transform** on the _shipA_OBJ_ model. This is important since this will be the point that the ship rotates from. If your ship is no longer in view, press F (find) to move the view.

1. We want the ship pointing in the positive Z direction. The direction of the blue arrow. Select your _shipA_OBJ_ model and set it's rotation to X=0, y=180, z=0

1. Select the _Main Camera_ object in your prefab and reset it's transform. This will move it to where the ship is.

1. Position the camera so that it's behind and a bit higher than the ship. It should end up looking like below. With the ship at the bottom of the screen, and not taking up too much space.

   ![Top View](https://raw.githubusercontent.com/wiki/CoderDojo-Ennis/UnityDefender/Images/08_CameraPosition.png)

1. Exit the prefab editor and in your **Hierarchy** change the _Player_ game object's position to be in the center of your world. This should be: X=500, Y=150, Z=500