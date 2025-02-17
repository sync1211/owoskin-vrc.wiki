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

### Settings

#### Log scan interval
The number of milliseconds to wait between checking the VRChat debug log for new sensations.

#### Intensity
The global intensity value for this effect.

#### Per-Sensation intensity
This dialog allows for configuration of the intensity of every sensation received from Worlds.

If a new sensation is received, it will automatically be added to the list.

The configured intensity of each sensation is based on the configured Intensity setting for this effect.
![Dialog for configuring the intensity of each known sensation](https://github.com/user-attachments/assets/7a52f4a8-3a4a-4683-b8cf-8103805bba46)


## Presets

The Presets effect enables avatar creators to trigger custom sensations via OSC.

Please refer to the [VRChat Avatar Setup Tutorial](https://github.com/sync1211/owoskin-vrc/wiki/VRChat-Avatar-Setup#setting-up-avatar-parameters-for-presets) for instructions on setting up and triggering custom sensations.

![Screenshot of the presets configuration window](https://github.com/user-attachments/assets/c9d4aefe-0d52-4951-98b9-b2b48e14f898)


//TODO: Explain settings

## Audio

The Audio effect reacts to the system audio to play sensations in real time.

This program currently supports Sub-Bass, Bass and Treble as input channels.

As the sensations of each audio input channel cannot be played at the same time, they are ranked by priority.
As a result, the program will always play the sensation of the channel with the highest priority.
However, only channels with meet their minimum threshold are considered in this check.
For example:
* If Bass has a higher priority than Sub-Bass, the sensation of the Bass channel will be played
* However, if the minimum threshold of Bass is not met, the sensation of Sub-Bass will be played instead.

![grafik](https://github.com/user-attachments/assets/e9dbc650-ddf3-4ee6-b3bd-49f7a7d6f28b)

Each sensation is scaled using the minimum and maximum decibel thresholds.
A lower Max DB threshold results in a faster increase in intensity.

To find the correct decibel values for your use case, you can use the build-in audio monitor.

![grafik](https://github.com/user-attachments/assets/cd961b34-812b-4516-8173-2b2cf97a4ccd)

The audio device can be changed via the "Select Device" button.

>**NOTE:** The audio source is processed as stereo. Mono audio devices may result in inaccurate results!

Similar to other effects, the affected muscles and their maximum intensity for each channel can be adjusted via the "Configure" button.

![grafik](https://github.com/user-attachments/assets/c270daff-27e0-4139-99e3-37f863ae7c7e)
