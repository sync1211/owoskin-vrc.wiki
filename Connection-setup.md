
>[!Tip]
>The default connection settings don't need to be changed if OWOVRC, VRChat and the MyOWO app are running on the same device.

## Connection settings

The connection settings are located at the top of the main dialog.
![Main window](https://github.com/user-attachments/assets/67347844-0fa3-40b0-84eb-f953a58826ee)

These settings are used to configure the IP-Address of the MyOWO app (OWO IP) as well as the port used to receive data from VRChat (OSC Port).<br>
By default, the IP-Address is set to `127.0.0.1`, which always refers to the local computer.

## Connecting to OWO

After starting OWOVRC it will show up as "Unknown Game" in the "Game connection" section.

![MyOWO app](https://github.com/user-attachments/assets/77dd5f6d-206b-46fe-89b5-44671bfd1439)


For detailed instructions refer to the [How to play games](https://owogame.com/help/getting-started/3-how-to-play-games/) section in the [OWOGame manual](https://owogame.com/help/getting-started/).

## Auto-Detect MyOWO app

Clicking on the 🔎-Button next to the OWO IP field will start a scan for devices running the MyOWO App on the local network.
![MyOWO search dialog](https://github.com/user-attachments/assets/58ded4f0-6bae-4be1-b9e6-c24f5c84f4da)

Once an entry is selected, its IP-Address will be loaded into the OWO IP field.


## Automatic OSC connection

When the "Auto" checkbox next to the OSC Port field is checked, OWOVRC will be visible to any local VRChat clients via the [OSCQuery](https://docs.vrchat.com/docs/oscquery) protocol.<br>
On successful connection VRChat will display a popup message stating that it is sending data to OWOVRC.<br>
![VRChat connection popup](https://github.com/user-attachments/assets/7510afa8-a12a-430f-beb5-77d292413932)


## VRChat OSC port

OWOVRC uses the [OSC Protocol](https://docs.vrchat.com/docs/osc-overview) to receive data from VRChat.<br>

If VRChat is not running on the same computer as OWOVRC, VRChat needs to be launched with the [`--osc=<IP>:<port>` VRChat launch option](https://docs.vrchat.com/docs/launch-options#launch-option-list).<br>
In this case `<IP>` is the IP-Address of the computer running OWOVRC and `<port>` is the port specified in the "OSC Port" field (default: 9001).
<br>
Each port may only be used by a single program at a time. If another program is already running on the same port, OWOVRC will not be able to start.<br>
When using multiple OSC programs, via [VRCOSC](https://github.com/VolcanicArts/VRCOSC) or [VRCRouter](https://github.com/valuef/VRCRouter) for example, the port number needs to be changed to a port number that is not currently in use.<br>
(This is **not** necessary when the "Auto" setting is enabled as the connection between OWOVRC and VRChat will be handled automatically via the [OSCQuery](https://docs.vrchat.com/docs/oscquery) protocol)

>[!NOTE]
>Only ports from 1025-65535 can be used by OWOVRC. Refer to the [[FAQ|FAQ#why-cant-i-choose-an-osc-a-port-below-1024]] for more information.
