## Workspace detection
To avoid loading for Lua projects not related to World of Warcraft, all settings will be specific to the workspace instead of the global user settings; and this extension will only activate when either:
- the extension was previously loaded in the workspace.
    - *details: a `settings.json` with `Lua.workspace.library` containing a path with the substring `wow-api` exists in the workspace.*
- a [.toc](https://warcraft.wiki.gg/wiki/TOC_format) file exists.
    - *details: a `.toc` file with the `## Interface:` directive exists in the workspace.*
- the `Activate WoW API extension` command is used.

## Configuration scope
To avoid interfering with other Lua projects that are not related to WoW, the following LuaLS settings are automatically configured in the workspace by default. Note that workspace settings have [precedence](https://code.visualstudio.com/docs/getstarted/settings) over user settings.
- `Lua.workspace.library`
- `Lua.runtime.version`
- `Lua.runtime.builtin`

![](https://github.com/user-attachments/assets/4e951db2-e6f8-4b1b-9eb7-675d5b1258c1)
