## Workspace vs User settings
Workspace settings have [precedence](https://code.visualstudio.com/docs/getstarted/settings#_settings-precedence) over user settings, this means that any settings in the workspace will override the respective user setting.
- Workspace and user settings are not merged; either a specific workspace setting gets used (if it exists), or the user setting.
- Even empty arrays like `"Lua.workspace.library": []` will override the user setting.

> [!IMPORTANT]
To keep things simple the extension _actively purges_ the relevant Workspace settings when the User settings are used, and vice versa. See [Dev Mode](#dev-mode) to disable this functionality.

You can review the [settings.json](https://code.visualstudio.com/docs/configure/settings#_settings-json-file) file in the Command Palette.

![](https://github.com/user-attachments/assets/e8b4ae42-3252-4d89-a5f4-0eabbd0bb121)

## Configuration scope
The following LuaLS settings are automatically configured in either workspace or user settings with `wowAPI.luals.configurationScope`.
- `Lua.workspace.library`
- `Lua.runtime.version`
- `Lua.runtime.builtin`

![](https://github.com/user-attachments/assets/a1d66e1f-6bbf-4d36-8bc7-62f20c11d20d)

## Dev Mode
If you require full control of these configurations for e.g. the following reasons:
- You want to choose which (sub)folders are added to `Lua.workspace.library`
- You have other Lua code and do not want to be restricted to the WoW version of Lua 5.1
- You use both Workspace settings, and User settings as a default fallback. Which then my apologies for actively purging either of the settings.

By manually adding the `"wowAPI.devMode": true` configuration setting in either the Workspace or User `settings.json` this will tell the extension not to touch any configuration settings. The drawback is you will have to keep the extension version in the paths manually updated.

### Reference examples
The default configuration: The Lua from LuaLS is replaced with our own version, and all folders are loaded.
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
        "~\\.vscode\\extensions\\ketho.wow-api-0.19.0\\Annotations",
    ],
```

Dev Mode is enabled, Lua is not replaced and the `Lua` and `FramexmlAnnotations` folders are excluded.
```json
    "wowAPI.devMode": true,
    "Lua.workspace.library": [
        "~\\.vscode\\extensions\\ketho.wow-api-0.19.0\\Annotations\\Core",
        "~\\.vscode\\extensions\\ketho.wow-api-0.19.0\\Annotations\\Interface",
        "~\\.vscode\\extensions\\ketho.wow-api-0.19.0\\Annotations\\Libraries",
    ],
```

## Multi-root Workspaces
[Multi-root Workspaces](https://code.visualstudio.com/docs/editing/workspaces/multi-root-workspaces) are currently untested.