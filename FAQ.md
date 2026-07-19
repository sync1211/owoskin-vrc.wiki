## Why do I get a Windows Firewall popup when launching OWOVRC for the first time?

OWOVRC may trigger a Windows Firewall dialog to open on first launch as it receives data over the network (OSC).<br/>
A firewall exception for OWOVRC is only needed when running OWOVRC on a separate device from VRChat as Windows Firewall will block incoming OSC messages otherwise.

## What are the `.pdb` files included in the download?

PDB files contain additional data about a program to make debugging easier.<br/>

These files are not used by the program and can be deleted.

## What are the `.json` files that appear in the program's directory?

These files are used to store the programs settings and preferences.<br/>

While it is possible to modify them by hand, it is recommended to use the user-interface for configuration instead.<br/>

## Why does OWOVRC display a warning when running as administrator?<br/>

It is not advised to run applications as administrator unless absolutely required.<br/>
OWOVRC does not access any administrator-only resources and, as such, does not need to be ran as administrator.

While OWOVRC does nothing that would be considered unsafe, it is better to be safe than sorry when dealing with data produced by user-generated content -henceforth the warning.

## Why can't I choose an OSC a port below 1024?

Only applications running as administrator can receive data on ports below 1024.<br/>

This restriction is hard-coded and cannot be bypassed by running the program as administrator.<br/>

See [[Why is it discouraged to run the program as administrator?|FAQ#why-does-owovrc-display-a-warning-when-running-as-administrator]] for more information.

## Can I run this program alongside other OWO integrations?

By default, the My OWO App only supports one connection at a time.

## Does this program support Linux?

The [[CLI Version of OWOVRC|UI-vs-CLI-Version#cli-version]] is available with native Linux support.<br/>
Unfortunately, a Linux-compatible version of the UI has not been implemented yet.<br/>

As a workaround; The Windows-Native UI for OWOVRC has been tested to work on Wine 9.18 or later.<br/>
See [[Running on Linux|Running-on-Linux]] for more details.

## Is it possible to package sensation presets for sharing?

Yes! Simply include the `oscPresets.json` from the application's directory which can be imported via the presets dialog.<br/>   
For more information see: [[Importing existing sensation presets|VRChat-Avatar-Setup#importing-existing-sensation-presets]]

## Why does the "Velocity" effect not work when in a vehicle?

Most vehicle implementations do not set the player's velocity values that the effect relies on.<br/>   
World creators are welcome to update the values themselves or use [OWO WorldIntegrator](https://github.com/RevoForge/Vrchat-OWO-Integration) instead.

## Why does the program show a warning about a missing file on first startup?

The warning "Failed to load X effect settings: file does not exist" appears on first startup as there are no saved settings to load.<br/>
This warning can be ignored if no settings have been changed.

For more information see: [[What are the .json files that appear in the program's directory?|FAQ#what-are-the-json-files-that-appear-in-the-programs-directory]]

## Does this program work with bHaptics?

OWOVRC cannot send sensations to bHaptics devices.<br/>
Avatars set up to work with bHaptics colliders will work in a limited capacity.<br/>
For more information refer to: [[Setting up OWOSuit colliders|VRChat-Avatar-Setup#setting-up-owosuit-colliders-owovrc]]

## Can the avatar prefabs be used with other integrations (e.g. [Shadoki](https://github.com/shadorki/vrc-owo-suit))?

While not guaranteed, the prefab from the [[Avatar Colliders Setup|VRChat-Avatar-Setup#setting-up-owosuit-colliders]] is compatible with Shadoki's integration.