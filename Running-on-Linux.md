>[!Note]
>Currently, only [[OWOVRC.CLI|UI-vs-CLI-Version#cli-version]] has native support for Linux.<br/>
In most cases, the UI version can be run under Linux via Wine.

## CLI Version (native)
OWOVRC provides a native Linux executable for the commandline (CLI) version, downloadable via the [GitHub Releases Page](https://github.com/sync1211/owoskin-vrc/releases). <br/>

Additionally, AUR packages are available for users of ArchLinux and its derivatives: [owovrc-cli](https://aur.archlinux.org/packages/owovrc-cli) and [owovrc-cli-bin](https://aur.archlinux.org/packages/owovrc-cli-bin)

## Running via Wine

>[!Important]
>You will need at least **Wine 9.18** to run OWOVRC! If your distro does not provide this version, try [[running it via Bottles|Running-on-Linux#running-via-bottles]].


* Install Wine and Wine-Mono via your preferred method. 
* Install the Windows version of [.NET 10.0 Runtime](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) via Wine (Launching OWOVRC will prompt you to download it)
![grafik](https://github.com/user-attachments/assets/125f0a58-7a22-435c-80f7-df4d8d5bc6fa)
* Run OWOVRC via Wine

### Known issues
* Audio effects may not work on all distros.
* UI layout, font and font sizes may be set incorrectly

![grafik](https://github.com/user-attachments/assets/45ea628f-cf71-43e8-9185-e0c832810909)

## Running via [Bottles](https://usebottles.com/)
* Create a new bottle using any runner with a **version of 9.18 or higher**.
* Install .NET via the same method as in the Wine setup above (Use "Launch executable" to select the downloaded .NET installer)
* Run OWOVRC