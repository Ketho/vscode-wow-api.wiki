To avoid loading for Lua projects not related to World of Warcraft, there are a couple of measures in place.

## Changing settings
>[!WARNING]
Any old settings will _not_ be automatically cleaned up. This is a hands-off approach to give full control and to avoid messing with any custom settings.

> [!TIP]
It's recommended to edit the JSON files directly when cleaning up the configuration, after having changed a setting and restarting vscode.

![](https://github.com/user-attachments/assets/82643feb-261f-4729-881b-a1c15bf16402)

## Configuration scope
The following LuaLS settings are automatically configured in either workspace or user settings with `wowAPI.luals.configurationScope`.
- `Lua.workspace.library`
- `Lua.runtime.version` (if `wowAPI.luals.setLuaRuntime` is true)
- `Lua.runtime.builtin` (if `wowAPI.luals.setLuaRuntime` is true)

![](https://github.com/user-attachments/assets/99205990-ab96-4edf-9173-0aad20c50ddd)

Note that workspace settings have [precedence](https://code.visualstudio.com/docs/getstarted/settings#_settings-precedence) over user settings. This means that any settings in the workspace will override the respective user setting.  
- Workspace and user settings are not merged; either a specific workspace setting gets used (if it exists), or the user setting.
- Even empty arrays for a setting in the workspace count as existing and would override the user setting.

### Set Lua Runtime
If `wowAPI.luals.setLuaRuntime` is enabled (default), then the standard Lua libraries are replaced by the WoW Lua version.
```json
"Lua.workspace.library": [
    "~\\vscode-luals\\wow-api\\Annotations",
],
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
```

If `wowAPI.luals.setLuaRuntime` is disabled, then the standard Lua libraries are not replaced and the `Annotations/Lua` folder will not be loaded.
```json
"Lua.workspace.library": [
    "~\\vscode-luals\\wow-api\\Annotations\\Data",
    "~\\vscode-luals\\wow-api\\Annotations\\Interface",
    "~\\vscode-luals\\wow-api\\Annotations\\Libraries",
    "~\\vscode-luals\\wow-api\\Annotations\\Type",
    "~\\vscode-luals\\wow-api\\Annotations\\Widget"
],
```
>[!WARNING]
You will need to remove `Lua.runtime.version` and `Lua.runtime.builtin` manually after disabling this option.