> In the documentation it's assumed that you have aliased ue4tools to ue

# The `generate` command

Generates IDE project files for the Unreal project.  

If no arguments are provided, it will check for an existing `.ueproject` file in the current directory.  
If none is found, it won't do anything.

Available IDE options:
- VSCode
- XCode
- Visual Studio
- CLion

```bash
ue generate vscode
```