> In the documentation it's assumed that you have aliased ue4tools to ue

# The `run` command
Runs the editor with a project.  

If no arguments are provided, it will check for an existing `.ueproject` file in the current directory.  
If none is found, it won't do anything.

To open the editor without a project use the `gui` subcommand of the [[new]] command.

Note that the [[build]] command must be used to build the Editor for the project before it can be run if the project contains any C++ code. Blueprint-only projects do not have this requirement.

>By default the Editor will be invoked with the path to the `.uproject` file for the Unreal project in the current directory, as well as the `-stdout` and `-FullStdOutLogOutput` flags which ensure log output is printed under **Windows**.  
Any additional arguments that are specified will be appended to these flags.