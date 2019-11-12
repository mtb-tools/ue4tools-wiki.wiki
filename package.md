> In the documentation it's assumed that you have aliased ue4tools to ue

# The `package` command
Packages a build of the Unreal project or plugin in the current directory.

The packaged build will be placed in a subdirectory called “dist” inside the current working directory (short for “distribution”.)

When packaging a project, the first optional parameter is used to specify the build configuration to build and package, which can be any of the valid [UE's build configuration](https://docs.unrealengine.com/en-US/Programming/Development/BuildConfigurations/index.html):
-    Debug
-    DebugGame
-    Development
-    Shipping
-    Test

If no build configuration is explicitly specified then the **Shipping** configuration will be built and packaged by default. Note that plugins are always packaged in both **Development** and **Shipping** configurations.

