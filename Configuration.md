## Changing settings
>[!IMPORTANT]
Any old configurations after toggling settings will _not_ be automatically cleaned up. This is a hands-off approach to give users full control and to avoid messing with any custom settings.

> [!TIP]
It's recommended to edit JSON files directly when cleaning up the configuration, after having changed a setting and restarting VS Code.

![](https://github.com/user-attachments/assets/e8b4ae42-3252-4d89-a5f4-0eabbd0bb121)

## Configuration scope
The following LuaLS settings are automatically configured in either workspace or user settings with `wowAPI.luals.configurationScope`.
- `Lua.workspace.library`
- `Lua.runtime.version` (if `wowAPI.luals.setLuaRuntime` is true)
- `Lua.runtime.builtin` (if `wowAPI.luals.setLuaRuntime` is true)

![](https://github.com/user-attachments/assets/8b3969b8-f902-4162-8f22-579d87e510a7)

Note that workspace settings have [precedence](https://code.visualstudio.com/docs/getstarted/settings#_settings-precedence) over user settings. This means that any settings in the workspace will override the respective user setting.  
- Workspace and user settings are not merged; either a specific workspace setting gets used (if it exists), or the user setting.
- Even empty arrays like `"Lua.workspace.library": []` will override the user setting.

### Set Lua Runtime
>[!NOTE]
This option was added for users who have both normal and WoW Lua code in their workspace, e.g. for tooling.

If `wowAPI.luals.setLuaRuntime` is enabled (default), then the standard Lua libraries are replaced by the WoW Lua version.
```json
"Lua.workspace.library": [
    "~\\.vscode\\extensions\\ketho.wow-api-0.16.6\\Annotations",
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

If `wowAPI.luals.setLuaRuntime` is disabled, then the standard Lua libraries are not disabled and the [Annotations/Lua](https://github.com/Ketho/vscode-wow-api/tree/master/Annotations/Lua) folder will not be loaded.
```json
"Lua.workspace.library": [
    "~\\.vscode\\extensions\\ketho.wow-api-0.16.6\\Annotations\\Data",
    "~\\.vscode\\extensions\\ketho.wow-api-0.16.6\\Annotations\\Interface",
    "~\\.vscode\\extensions\\ketho.wow-api-0.16.6\\Annotations\\Libraries",
    "~\\.vscode\\extensions\\ketho.wow-api-0.16.6\\Annotations\\Type",
    "~\\.vscode\\extensions\\ketho.wow-api-0.16.6\\Annotations\\Widget"
],
```
>[!WARNING]
You will need to remove `Lua.runtime.version` and `Lua.runtime.builtin` manually after disabling this option.