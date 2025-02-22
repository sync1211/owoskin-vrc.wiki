⚠️ Running on Linux is **not officially supported**, any bugs reported need to be reproducible on Windows 10 22H2 or later.

## Known issues
* The program will show a warning about running as administrator on startup.
* Audio effects may not work on all distros.
* UI layout, font and font sizes may be set incorrectly

![grafik](https://github.com/user-attachments/assets/45ea628f-cf71-43e8-9185-e0c832810909)

## Running via Wine

>**NOTE:** You will need at least **Wine 9.18** to run OWOVRC! If your distro does not provide this version, try using [Bottles](https://github.com/sync1211/owoskin-vrc/wiki/Running-on-Linux#running-via-bottles).


* Install Wine and Wine-Mono via your preferred method. 
* Install the Windows version of [.NET 8.0 Runtime](https://dotnet.microsoft.com/en-us/download/dotnet/8.0) via Wine (Launching OWOVRC will prompt you to download it)
![grafik](https://github.com/user-attachments/assets/125f0a58-7a22-435c-80f7-df4d8d5bc6fa)
* Run OWOVRC via Wine

## Running via [Bottles](https://usebottles.com/)
* Create a new bottle using any of the following Runners
    * kron4ek (9.18 or later)
    * caffe (9.2 or later)
* Install .NET via the same method as in the Wine setup above (Use "Launch executable" to select the downloaded .NET installer)
* Run OWOVRC