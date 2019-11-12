> In the documentation it's assumed that you have aliased ue4tools to ue

## Settings file (.uetoools)
A simple json file with a few options.  
Local `.uetools` overides global values.  
Here is the default one:

```json
{
    "ue_root" : "/path/to/UEXX.X.app",
    "default_build" : "Development Editor"
}
```

Any settings can be directly set from the command line using the [[set]] command:

```bash
ue set root "/path/to/UEEngine"
```