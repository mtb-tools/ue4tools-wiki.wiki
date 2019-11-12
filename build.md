> In the documentation it's assumed that you have aliased ue4tools to ue

# The `build` command
Builds the Editor modules for the Unreal project or plugin.

## Usage
```bash
ue build [CONFIGURATION] [TARGET] [EXTRA ARGS]
```

### Configuration 
is one of [UE's build configuration](https://docs.unrealengine.com/en-US/Programming/Development/BuildConfigurations/index.html):

- **Debug**
- **DebugGame**
- **Development**

If no build configuration is explicitly specified then the **Development** configuration will be built by default.

### Target 
is one of [UE's build target](https://docs.unrealengine.com/en-US/Programming/Development/BuildConfigurations/index.html):
- Editor
- Client
- Server

If no target is explicitly specified then the **Editor** target will be built by default. **This parameter is ignored when building Unreal plugins.**

If no arguments are provided, it will check for an existing `.ueproject` or `.ueplugin` file in the current directory.  
If none is found, it won't do anything.

## Examples:
```bash
# Build the Editor modules for a project or plugin using the default Development configuration
ue4 build

# Build the Editor modules for a project or plugin, explicitly using the Development configuration
ue4 build Development

# Build the Editor modules for a project or plugin using the Shipping configuration
ue4 build Shipping

# Build the Editor modules for a project using the Development configuration
ue4 build Development Editor

# Build the Editor modules for a project using the Shipping configuration
ue4 build Shipping Editor

# Build the Client target for a project using the Development configuration
# (This only works if you've defined a Client target .Build.cs file)
ue4 build Development Client

# Build the Server target for a project using the Development configuration
# (This only works if you've defined a Server target .Build.cs file)
ue4 build Development Server
```
