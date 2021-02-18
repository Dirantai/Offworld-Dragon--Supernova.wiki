# Welcome to the Offworld-Dragon--Supernova wiki!

Yeah that's right, you want to know what the hell I have done, Right?
Well right this way!

## Controls

* **W/S** - Forwards and Back
* **A/D** - Left and Right
* **Space/L Ctrl** - Up and Down
* **Q/R** - Roll Left or Right
* **V** - Drift Mode
* **C** - Change Camera
* **Tab** - Free Cam
* **Left Click** - Shoot
* **Right Click** - Fire Missile
* **Middle Mouse Click** - Lock On Target
* **Equals** - Open/Close Enemy Spawner

## Ship Setup

Player Ships require a specific setup, down below is how to setup a player ship.
**on an empty GameObject:**
* A Rigidbody - For physics, duh
* Ship System 2 Script - The Main Controller
* Gun Test - The Gun Controller
* Ship UI - Will be Updated to handle all player UI, right now only handles health and shields
* Wingman System - Used by allied AI to form an element with you
* Change Camera - Depricated but still necessary because I am too lazy to clean it
* Missile System - Missile Controller

Now that you have setup the Base Object, add inside another empty object and within that new empty object the model of the ship.
The second object will be the main "Pivot" point of the model, which is "animated" by the controller.

Next You need the Camera. Get the CameraRig prefab in the prefabs folder and stick it under the Ship Base.

**Under the Model**

here you also apply your turrets, turret presets are based on models too, which I'll document on how to make custom turret models later. For now, get a preset turret from the numerous ship prefabs below and set it up.

Lastly are all visual effects. Thrusters are particle effects. Depending on the rotation of the thruster, it will animate based on inputs.
(note that the direction of the thruster is opposite of the local Z axis arrow.)


like this:
Ship Base
    > Camera Rig
    > Ship Model Pivot
        > Ship Model
               > Ship Thrusters
               > Ship Turrets


