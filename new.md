> In the documentation it's assumed that you have aliased ue4tools to ue

# The `new` command

This command was the first reason for ue4tools to ever exist.

## `gui`
This command will open the editor without an Unreal project (useful for creating new projects).  
All the remaining arguments will be passed to the Editor.
## `project`
This command can:
- Create an UE4 Project from the cli only, CPP or Blueprint
- Add any Content pack by default.
- Set defaults settings for project
```
ue new project "MyGame"
```

## `module`

This command can:
- Add module to an existing project.
- Add module to an existing plugin.
- Add any module as either **Runtime** or **Editor**

```
ue new module "MyModule"
ue new module -e "MyEditorModule"
```