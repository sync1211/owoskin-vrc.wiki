## Example avatar

This repository contains an [example avatar package](https://github.com/sync1211/owoskin-vrc/blob/master/Unity/Example%20Avatar.unitypackage), showcasing most avatar specific features.

## Setup Requirements
* [OWOVRC](https://github.com/sync1211/owoskin-vrc)
* [VRCFury](https://vrcfury.com/)
* OWO Skin Avatar prefab (Either from [OWOVRC](https://github.com/sync1211/owoskin-vrc/blob/master/Unity/OWOSkin%20Prefab.unitypackage) or [Shadoki](https://github.com/shadorki/vrc-owo-suit))

## Setting up OWOSuit colliders (OWOVRC)

>***NOTE:*** If your avatar is already set up for Shadoki, you're already good to go!

[OWOVRC avatar.webm](https://github.com/user-attachments/assets/a4741cda-6fa0-4407-882c-816d2fe864e7)


1. Import the OWOSkin Prefab
2. Drag the `OWO Skin` Prefab onto your avatar
3. Align the colliders with your avatar (You do **not** need to move the colliders into your avatar's hierarchy. Just align them in your scene!)

## Setting up custom sensation presets

https://github.com/user-attachments/assets/8701861f-df7e-43b1-b5ca-bcf3e1ad8f29

1. Download [OWO Sensations Creator](https://owo-game.gitbook.io/owo-api/tools/sensations-creator)
2. Create your sensation and export it as a .owo file
3. Import it into OWOVRC by switching to "Presets" and clicking "Configure"
4. Create a parameter as shown on the example avatar

There are 4 example sensations included in this package.

## Setting up avatar parameters for presets

### Triggering presets
To call a preset, create a boolean parameter named `OWO/SensationsTrigger/<YOUR PRESET NAME>` and set it to true via a menu or [VRC Parameter Driver](https://creators.vrchat.com/avatars/state-behaviors/#avatar-parameter-driver).

![grafik](https://github.com/user-attachments/assets/c319b7e2-8e71-45ad-874f-b1a19fd74160)

>***NOTE:*** Make sure to reset the value of your sensation parameter after leaving the animation state as VRChat will only send OSC messages on value changes.

To control the intensity of the sensation preset, create a float parameter instead and set its value to the desired intensity. (1 = 100%)

![grafik](https://github.com/user-attachments/assets/a08cdb58-ecfa-4ab8-8bb9-d137ae9c6007)


### Triggering presets on specific muscles
To apply a preset to a specific set of muscles, append the muscles/muscle group to the name of the preset.
For example: `OWO/SensationsTrigger/<YOUR PRESET NAME>/arm_r` will apply the senstion to the right arm only.

>**NOTE:** The sensation needs to be exported with "Export with muscles" set to OFF to be able to control what muscles it runs on!  
>If no muscle is specified (i.e. if it's triggered via `OWO/SensationsTrigger/<YOUR PRESET NAME>`) the sensation will play without any muscles!  
>To play a sensation on all muscles, use the `all` muscle group: `OWO/SensationsTrigger/<YOUR PRESET NAME>/all`

The following muscles and groups are supported (case-sensitive):

Muscles:
* pectoral_r
* pectoral_l
* abdominal_r
* abdominal_l
* arm_r
* arm_l
* dorsal_r
* dorsal_l
* lumbar_r
* lumbar_l

Groups:
* all
* upperChest
* frontMuscles
* backMuscles
* leftMuscles
* rightMuscles