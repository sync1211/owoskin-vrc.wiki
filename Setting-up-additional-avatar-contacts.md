OWOVRC's collider prefab only interacts with parts of an avatar via the standard "Body" contact tags of the VRChat SDK. (e.g. "Body Parts > Hand")
<br>
However, VRChat has recently added [additional built-in contact tags](https://creators.vrchat.com/common-components/contacts/built-in-contact-tags#object-traits) for object/world interactions.

## Additional contact setup
![Additional Avatar Contacts for Combat interactions](https://github.com/user-attachments/assets/3572972b-33b0-4eed-a5d9-5fafefdcf788)

A package containing additional contact setups can be downloaded from the [Releases Page](https://github.com/sync1211/owoskin-vrc/releases).<br>
These contain prefabs for setting up additional VRChat Contact Receivers for different types of interactions as well as an example item which utilizes these setups.<br>
<br>
The setup of these contacts is similar to the [[Avatar Colliders Setup|Avatar-Colliders-Setup]].<br>
<br>
To utilize the sensations provided in the package; simply import the `<Interaction-Name>_Presets.json` file as sensations presets.<br>
(See [[Importing existing sensation presets|Sensation-Presets-Setup#importing-existing-sensation-presets]] for a guide on how to import preset collections.)

## Custom contact setup

To create custom contacts (e.g. for custom item or world interactions), copy the default OWO Skin prefab and adjust the `Filtering`, `Collision Tags` and `Receiver` values of the `VRC Contact Receiver` script.<br>

![VRC Contact Receiver Settings](https://github.com/user-attachments/assets/6688df43-28ca-40f1-9054-706c32a1e26f)

To trigger a custom sensation, set the `Parameter` field of the Contact Receiver to match the name of the desired preset.<br>
(Do **NOT** remove the muscle names at the end of the parameter. Otherwise the sensation will play on all muscles at once!)
<br>
See [[Creating custom sensation presets|Sensation-Presets-Setup#setting-up-custom-sensation-presets]] and [[Setting up avatar parameters for presets|Sensation-Presets-Setup#setting-up-avatar-parameters-for-presets]] for more information.
