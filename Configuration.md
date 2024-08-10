To avoid loading for Lua projects not related to World of Warcraft, there are a couple of measures in place.

## Workspace detection
This extension will only activate when either:
- the extension was previously loaded in the workspace.
    - *details: a `settings.json` with `Lua.workspace.library` containing a path with the substring `wow-api` exists in the workspace.*
- a [.toc](https://warcraft.wiki.gg/wiki/TOC_format) file exists.
    - *details: a `.toc` file with the `## Interface:` directive exists in the workspace.*
- the "Activate WoW API extension" command is used.

## Configuration scope
The following LuaLS settings are automatically configured in the workspace by default.
- `Lua.workspace.library`
- `Lua.runtime.version`
- `Lua.runtime.builtin`

![](https://github.com/user-attachments/assets/99205990-ab96-4edf-9173-0aad20c50ddd)

Note that workspace settings have [precedence](https://code.visualstudio.com/docs/getstarted/settings#_settings-precedence) over user settings. This means that any settings in the workspace will override the respective user setting.  
- Workspace and user settings are not merged; either a specific workspace setting gets used (if it exists), or the user setting.
- Even empty arrays for a setting in the workspace count as existing and would override the user setting.

>[!NOTE]
When switching between workspace and user settings with `wowAPI.luals.configurationScope` , the old setting will _not_ be automatically cleaned up.

## Lua runtime
The standard Lua libraries are replaced by setting `Lua.runtime.version` to 5.1 and disabling all its libraries in `Lua.runtime.builtin`, so the WoW Lua version can be loaded.

### Set Lua Runtime
Disabling the `wowAPI.luals.setLuaRuntime` (default = true) option would be useful for users who also have normal Lua code (for e.g. tooling) in the workspace.

>[!WARNING]
Actually both Lua and WoW Lua will be loaded, instead of only the Lua standard libraries. Ideally the [`Annotations/Lua`](https://github.com/Ketho/vscode-wow-api/tree/master/Annotations/Lua) path could be excluded by listing the other folders separately in `Lua.workspace.library`, but this is currently unsupported. The old setting will _not_ be automatically cleaned up.