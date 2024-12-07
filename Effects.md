Effects are modules which trigger sensations.

## Colliders

The Colliders effect uses colliders on avatars to trigger sensations.
This effect is based on [Shadoki's Avatar Integration](https://github.com/shadorki/vrc-owo-suit) and is compatible with all avatars using this system. 

Refer to the [VRChat Avatar Setup Tutorial](https://github.com/sync1211/owoskin-vrc/wiki/VRChat-Avatar-Setup#setting-up-owosuit-colliders-owovrc) for instructions on how to set up the required colliders for your avatar.

![Example avatar with colliders visible](https://github.com/user-attachments/assets/2e84dddb-d2d4-4d34-b84a-206a6ae342d0)


//TODO: explain settings

## Velocity

The Velocity effect triggers wind and impact sensations based on the player's in-game speed and movement direction.

This effect works with any avatar without additional setup.

(This is done by reading the `VelocityX`, `VelocityY`, `VelocityZ` and `VelocityMagnitude` properties present on all avatars by default)

>**NOTE:** This effect does not work with most vehicles implementations as they have their own internal speed property. 

//TODO: explain settings

## OWI / WorldIntegrator

The OWI effect works as a client for the [OWO World Integrator](https://github.com/RevoForge/Vrchat-OWO-Integration) by RevoForge & SonoVR.  

This effect requires a world to use OWO World Integrator. Documentation for setting up World Integrator for world creators can be found in the [OWO World Integrator Repository](https://github.com/RevoForge/Vrchat-OWO-Integration/blob/main/Assets/O.W.I/Documents/VRC%20OWO%20System%20World%20integration%20-%20Advanced.pdf).  

Additionally, debug logging has to be enabled in the VRChat client, as OWI uses the VRChat debug log (Located at `%userprofile%\AppData\LocalLow\VRChat\VRChat`) for sending sensations.

![VRChat 'Debug' settings page with the 'Logging' setting enabled](https://github.com/user-attachments/assets/dc6a31eb-4feb-4f10-9413-6d401e34b6fa)

//TODO: Explain settings

## Presets

The Presets effect enables avatar creators to trigger custom sensations via OSC.

Please refer to the [VRChat Avatar Setup Tutorial](https://github.com/sync1211/owoskin-vrc/wiki/VRChat-Avatar-Setup#setting-up-avatar-parameters-for-presets) for instructions on setting up and triggering custom sensations.

![Screenshot of the presets configuration window](https://github.com/user-attachments/assets/c9d4aefe-0d52-4951-98b9-b2b48e14f898)


//TODO: Explain settings