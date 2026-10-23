Common problems and their solutions

## OWOVRC disconnects from the MyOWO App once the app is minimized.

Make sure that "Let this app run in background" is enabled for MyOWO.</br>

(Changes to this setting will only be applied after restarting MyOWO)

## The colliders effect stops after a few seconds.

This can happen if the colliders have not sent an update within a set number of calculation cycles.<br/>

This value can be increased within the colliders config file `colliders.json`.

## OWOVRC does not react to VRChat.

Click "Reset config" in the VRChat OSC settings before connecting to OWO.</br>

If this does not work, delete the cached avatar OSC settings at `%userprofile%\AppData\LocalLow\VRChat\VRChat\OSC`.

Make sure the OSC port is set to VRChat's **output** port. (See [VRChat ports](https://docs.vrchat.com/docs/osc-overview#vrchat-ports) for default ports)</br>

If you are using VRChat's `--osc` [commandline switch](https://docs.vrchat.com/docs/launch-options#launch-option-list), make sure that `outIP` is set to the IP of the device running OWOVRC and that OWOVRC is not blocked by your firewall.

## The WorldIntegrator client does not trigger any sensations.

Disconnect and re-connect OWOVRC from OWO.

Make sure debug logging is enabled in the VRChat client.</br>

Delete all log files (prefixed with `output_log_`) in `%userprofile%\AppData\LocalLow\VRChat\VRChat`.</br>

Check if the latest log file is being updated by the game. Log entries sent by OWI will contain the string "VRC_OWO_WorldIntegration".</br>

If these steps do not work; Set the Log Level in OWOVRC to "Debug" and look for a message that says "Found VRChat log at <path>" when starting the connection to OWO. Make sure that `<path>` refers to your VRChat config file.

## The WorldIntegrator effect stops working after restarting VRChat

Please disconnect and re-connect OWOVRC from the OWO when restarting VRChat to clear the runtime state of each effect. (Settings won't be affected)</br>

WorldIntegrator works by reading VRChat's debug log file. Restarting VRChat can result in a new debug log file to be created while WorldIntegrator is still using the log from the previous session.

## OWOVRC displays a warning about running as administrator.

See [[Why does OWOVRC display a warning when running as administrator?|FAQ#why-does-owovrc-display-a-warning-when-running-as-administrator]].

## OWOVRC creates JSON files in my user directory. OWOVRC forgets settings when run via a shortcut.

OWOVRC saves its settings as JSON files in its working directory.</br>

When running OWOVRC from a shortcut, the settings will be saved in the "Start in" field defined within the shortcut.

## VRChat is stuck on a black screen if started while OWOVRC is running

OWOVRC may sometimes block access to the VRChat debug log. To remedy this, make sure OWOVRC is in the "stopped" state before launching VRChat.

## A message about a missing Framework is displayed when trying to start OWOVRC.

Make sure the [.NET 9.0 Desktop Runtime (x64)](https://dotnet.microsoft.com/en-us/download/dotnet/9.0/runtime) is installed.

## Colliders don't work when interacting with some avatars

OWOVRC uses VRChat's body colliders for collision detection. The size and location of these colliders are determined by the avatar creator.</br>
If unconfigured, the default values for the body colliders may cause them to be too small or in a different location entirely.</br>

</br>
To debug this enable the Contacts Overlay through the VRChat settings and check if the OWOSkin contacts intersect with the body colliders of the avatar you want to interact with.</br>

![Radial Menu: Options -> Avatar -> Avatar Overlay -> Contacts](https://github.com/user-attachments/assets/7cc0eced-3f56-4aff-ba47-533e508b6442)

## I can't import the Unitypackage files

Verify that the downloaded files end with `.unitypackage` and not `.zip` or any other file extension.

If everything else fails; Manually import the files from the [`Unity`](https://github.com/sync1211/owoskin-vrc/tree/master/Unity) folder in this repository.
<br>
To do so; download the source code of this repository and copy the relevant subfolders into your Unity project.
