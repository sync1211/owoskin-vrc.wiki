## What are the `.pdb` files included with the executables?

PDB files contain additional data about a program to make debugging easier.

These files are not used by the program and can be deleted.

## What are the `.json` files that appear in the program's directory?

These files are used to store the programs settings and preferences.

While it is possible to modify them by hand, it is recommended to use the user-interface for configuration instead.

## Why does this program display a warning when running as administrator?

While I take great efforts to make this program as secure as possible, VRChat -like any popular online game- has a lot of trolls and bad actors.


To minimize the impact of a potential exploit (like Java's [Log4Shell vulnerability](https://en.m.wikipedia.org/wiki/Log4Shell)), it is recommended to avoid running the program as administrator.

## Why can't I choose an OSC a port below 1024?

Only applications running as administrator can receive data on ports below 1024.

This restriction is hard-coded and cannot be bypassed by running the program as administrator.

See [Why is it discouraged to run the program as administrator?](https://github.com/sync1211/owoskin-vrc/wiki/FAQ#why-does-this-program-display-a-warning-when-running-as-administrator).

## Can I run this program alongside other OWO integrations?

By default, the My OWO App only supports one connection at a time.

However, it is possible to bypass this limit by [using OWO Visualizer as middleware](https://github.com/sync1211/owoskin-vrc/wiki/Running-alongside-other-OWO-integrations)

## Does this program support Linux?

Unfortunately, OWOVRC is currently compiled exclusively for Windows.

However, OWOVRC has been tested to work on Wine 9.18 or later.

See [Running on Linux](https://github.com/sync1211/owoskin-vrc/wiki/Running-on-Linux) for more details.

## Is it possible to package sensation presets for sharing?

Yes! Simply include the `oscPresets.json` from the application's directory which can be imported via the presets dialog.   
For more information see: [Importing existing sensation presets](https://github.com/sync1211/owoskin-vrc/wiki/VRChat-Avatar-Setup#importing-existing-sensation-presets)

## Why does the Velocity effect not work when in a vehicle?

Most vehicle implementations do not set the player's velocity values that the effect relies on.   
World creators are welcome to update the values themselves or use [OWO WorldIntegrator](https://github.com/RevoForge/Vrchat-OWO-Integration) instead.

## Why does the program show a warning about a missing file on first startup?

The warning "Failed to load X effect settings: file does not exist" appears on first startup as the settings files have not yet been created.   
This warning can safely be ignored.