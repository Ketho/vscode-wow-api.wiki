## Workspace vs User settings
Workspace settings have [precedence](https://code.visualstudio.com/docs/getstarted/settings#_settings-precedence) over user settings, this means that any settings in the workspace will override the respective user setting.
- Workspace and user settings are not merged; either a specific workspace setting gets used (if it exists), or the user setting.
- Even empty arrays like `"Lua.workspace.library": []` will override the user setting.

You can review the [settings.json](https://code.visualstudio.com/docs/configure/settings#_settings-json-file) file via the Command Palette.

![](https://github.com/user-attachments/assets/e8b4ae42-3252-4d89-a5f4-0eabbd0bb121)

## Dev Mode
If you require full control of these configurations for e.g. the following reasons:
- You want to choose which (sub)folders are added to `Lua.workspace.library`
- You have other Lua code and do not want to be restricted to the WoW version of Lua 5.1

By manually adding the `"wowAPI.devMode": true` configuration setting in either the Workspace or User `settings.json` this will tell the extension not to touch any configuration settings. The drawback is you will have to keep the extension version in the paths manually updated.

### Reference examples
The default configuration: The Lua runtime is replaced with our own version, and all folders are loaded.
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
        "~\\.vscode\\extensions\\ketho.wow-api-0.20.2\\Annotations\\Core",
        "~\\.vscode\\extensions\\ketho.wow-api-0.20.2\\Annotations\\FrameXML\\Manual"
    ],
```

Dev Mode is enabled, the Lua runtime is not replaced and the `Core/Lua` and `FrameXML` folders are excluded.
```json
    "wowAPI.devMode": true,
    "Lua.workspace.library": [
        "~\\.vscode\\extensions\\ketho.wow-api-0.20.2\\Annotations\\Core\\Blizzard_APIDocumentationGenerated",
        "~\\.vscode\\extensions\\ketho.wow-api-0.20.2\\Annotations\\Core\\Data",
        "~\\.vscode\\extensions\\ketho.wow-api-0.20.2\\Annotations\\Core\\Libraries",
        "~\\.vscode\\extensions\\ketho.wow-api-0.20.2\\Annotations\\Core\\Type",
        "~\\.vscode\\extensions\\ketho.wow-api-0.20.2\\Annotations\\Core\\Widget",
    ],
```

## Multi-root Workspaces
[Multi-root Workspaces](https://code.visualstudio.com/docs/editing/workspaces/multi-root-workspaces) are currently untested.