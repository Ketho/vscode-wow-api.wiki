# [Workspace vs User settings](https://code.visualstudio.com/docs/configure/settings)
- Workspace settings only affect the workspace.
- User settings are set globally and affect all your workspaces/projects, if there is not a workspace setting.

The extension provides a "Configuration Scope" setting to automatically configure certain LuaLS settings in Workspace or User settings.

<img width="438" height="193" alt="image" src="https://github.com/user-attachments/assets/352f7687-42cd-4c30-8c11-1a9be2faa1b7" />

## Precedence
Workspace settings have [precedence](https://code.visualstudio.com/docs/getstarted/settings#_settings-precedence) over User settings, this means that any settings in the workspace will override the respective user setting.
> [!NOTE]  
> - Workspace and user settings are not merged; either a specific workspace setting gets used (if it exists), or the user setting.
> - Even empty arrays like `"Lua.workspace.library": []` will override the user setting.

## settings.json

Besides opening the settings UI, you can also edit the [settings.json](https://code.visualstudio.com/docs/configure/settings#_settings-json-file) file via the Command Palette.

![](https://github.com/user-attachments/assets/e8b4ae42-3252-4d89-a5f4-0eabbd0bb121)

## Mixing projects
If you're using User settings, but you also have a project that needs to use Workspace settings, then that one needs to explicitly have `"wowAPI.luals.configurationScope": "Workspace"` defined in the workspace.

(Otherwise the extension assumes you want User settings in all of your projects and you will keep losing most workspace settings.)

- How the settings should look like for a project with Workspace settings:

<img width="655" height="537" alt="image" src="https://github.com/user-attachments/assets/3c843ae3-33d7-4704-b30f-9a1c90b8ec74" />

- And in the workspace/user settings.json:

<img width="673" height="454" alt="image" src="https://github.com/user-attachments/assets/9326ebbc-0ecd-4eb6-ba86-f7b28d465602" />

## Dev Mode
If you require full control of these configurations for e.g. the following reasons:
- You want to choose which (sub)folders are added to `Lua.workspace.library`
- You have other Lua code and do not want to be restricted to the WoW version of Lua 5.1

By manually adding the `"wowAPI.devMode": true` configuration setting in either the Workspace or User `settings.json` this will tell the extension not to touch any configuration settings. The drawback is you will have to keep the extension version in the paths manually updated.

### Reference examples
The default configuration: The Lua runtime is replaced with our own version, and all folders in `Annotations/Core` are loaded.
```json
    "Lua.runtime.version": "Lua 5.1",
    "Lua.runtime.builtin": {
        "basic": "disable",
        "debug": "disable",
        "io": "disable",
        "math": "disable",
        "os": "disable",
        "package": "disable",
        "string": "disable",
        "table": "disable",
        "utf8": "disable"
    },
    "Lua.workspace.library": [
        "~\\.vscode\\extensions\\ketho.wow-api-0.20.4\\Annotations\\Core",
    ],
```

Dev Mode is enabled, the Lua runtime is not replaced and the `Annotations/Core/Lua` and `Annotations/Core/FrameXML` folders are excluded.
```json
    "wowAPI.devMode": true,
    "Lua.workspace.library": [
        "~\\.vscode\\extensions\\ketho.wow-api-0.20.4\\Annotations\\Core\\Blizzard_APIDocumentationGenerated",
        "~\\.vscode\\extensions\\ketho.wow-api-0.20.4\\Annotations\\Core\\Data",
        "~\\.vscode\\extensions\\ketho.wow-api-0.20.4\\Annotations\\Core\\Libraries",
        "~\\.vscode\\extensions\\ketho.wow-api-0.20.4\\Annotations\\Core\\Type",
        "~\\.vscode\\extensions\\ketho.wow-api-0.20.4\\Annotations\\Core\\Widget",
    ],
```

## Multi-root Workspaces
[Multi-root Workspaces](https://code.visualstudio.com/docs/editing/workspaces/multi-root-workspaces) are currently untested.