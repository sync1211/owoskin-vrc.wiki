This project contains two executables: `OWOVRC.UI` and `OWOVRC.CLI`.

### UI version (recommended)

`OWOVRC.UI` is the main application recommended for normal users.

It provides a comprehensive UI to adjust effect settings on the fly.

![UI](https://github.com/user-attachments/assets/8277343c-b159-460b-84b9-421eb371ede7)

### CLI version

`OWOVRC.CLI` is a simplified commandline-only version of the application for use in scripts.

> ***NOTE:*** Due to limitations of the audio library used, `OWOVRC.CLI` does not include any audio based effects at this time.<br>If you want to use the CLI version with the audio effect, you can include it by disabling [Native AOT](https://learn.microsoft.com/en-us/dotnet/core/deploying/native-aot/?tabs=windows%2Cnet8) and [trimming](https://learn.microsoft.com/en-us/dotnet/core/deploying/trimming/trim-self-contained) in the compilation options.

![CLI](https://github.com/user-attachments/assets/b57196b6-0c3e-4ca7-8064-32aa07832225)

Unlike the UI, the commandline version starts connecting to OWO and VRChat immediately after launching.

The CLI version shares its settings files with the UI version.  
We recommend using the UI version for configuration by placing both versions inside the same folder.

This version is compiled with [additional optimizations](https://learn.microsoft.com/en-us/dotnet/core/deploying/native-aot/), resulting in slightly reduced resource usage.
> ***NOTE:*** In most cases, the optimizations of this version do not make any noticeable performance difference in-game.