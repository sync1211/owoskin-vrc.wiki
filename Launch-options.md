OWOVRC supports a limited number of launch options when launched via commandline.
These range from automation to advanced configuration options.

Example:
```cmd
.\OWOVRC.UI.exe --start
```

## Available launch options

* `--start`: Starts connecting to OWO immediately after the app is launched. (This option is ignored by `OWOVRC.CLI`)
* *Advanced* `--affinity=<affinity>`: Sets the [thread affinity](https://en.wikipedia.org/wiki/Processor_affinity) for the application. (Used for CPU pinning, consult the [VRChat documentation](https://docs.vrchat.com/docs/launch-options#amd-inter-ccx-latency-and-core-affinity) for more information.)
* *Advanced* `--process-priority=<priority>`: Sets the process priority of the application (2=Highest, -2=Lowest)