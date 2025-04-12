# Frequently Asked Questions
- **Q:** I want the extension to _always_ load when opening Lua files instead of only for AddOns!
- **A:** Switch to User settings by setting the `Configuration scope` option to `User`, and activate the extension once with the `Activate WoW API extension` command or by opening an addon folder in the workspace.

![](https://github.com/user-attachments/assets/9843c7cd-e9ad-40a4-82de-022f83c74ed1)

## AddOn namespace
The [AddOn namespace](https://warcraft.wiki.gg/wiki/Using_the_AddOn_namespace) needs to be annotated with [@class](https://luals.github.io/wiki/annotations/#class) in each file. This way the language server knows about the shared table and also allows you to mutate it.

- `file1.lua`
```lua
---@class ns
local ns = select(2, ...)

ns.foo = "hello"
```

- `file2.lua`
```lua
---@class ns
local ns = select(2, ...)

ns.bar = "world"
```
![](https://github.com/Ketho/vscode-wow-api/assets/1073877/ec0d7c95-201c-4b4a-a378-29b058df558a)

The class name (e.g. `ns`) does not need to be unique unless there are multiple addons in your workspace.

## Deprecated API
If you intend to use deprecated APIs for Classic, the warning and strikethrough can be removed by disabling its diagnostic.

![](https://github.com/user-attachments/assets/710c5b4b-614a-4756-9d04-72119a7e0ad7)

## Classic support
There is currently no targeted support for Classic Era and Cataclysm Classic. But the hover tooltip will show the flavors a function exists in.

![](https://github.com/user-attachments/assets/c0ab3c31-79c4-4650-b1e3-88434edd47b7)

## Workspace detection
To avoid loading for Lua projects not related to World of Warcraft, there are a couple of measures in place.

This extension will only activate when either:
- the extension was previously loaded in the workspace.
    - *a `settings.json` with `Lua.workspace.library` containing a path with the substring `wow-api` exists in the workspace on startup.*
- a [.toc](https://warcraft.wiki.gg/wiki/TOC_format) file exists.
    - *a `.toc` file with the `## Interface:` directive exists in the workspace on startup.*
- the "Activate WoW API extension" command is used.

## Contributing
The extension *reflects* the state of the wiki, so if you create/update the wiki pages, it will be updated in the extension on the next release. Only functions on https://warcraft.wiki.gg/wiki/World_of_Warcraft_API which are not documented in [Blizzard_APIDocumentationGenerated](https://github.com/Gethe/wow-ui-source/tree/live/Interface/AddOns/Blizzard_APIDocumentationGenerated) will be synchronized.

For example [UnitLevel](https://warcraft.wiki.gg/wiki/API_UnitLevel) would be documented like so.
```lua
{{wowapi}}
Returns the level of the unit.
 level = UnitLevel(unit)

==Arguments==
:;unit:{{apitype|UnitToken}}

==Returns==
:;level:{{apitype|number}}
```

Alternatively, the script will look for a commented block in the wikitext of the API pages.
```lua
<!-- luals
---@param unit UnitToken
---@return number level
function UnitLevel(unit) end
-->
```

### Developing
- Linux: Refer to [SETUP.md](SETUP.md) if you want to run the Lua scripts which generate the documentation.
- Windows: I personally use LuaRocks on Windows but currently in the process of switching to WSL
  - https://ketho.github.io/2024/07/04/luarocks-on-windows/

## Acknowledgements
- [Blizzard Entertainment](https://www.blizzard.com/)
- [LuaLS](https://github.com/LuaLS/lua-language-server) - [Sumneko](https://github.com/Sumneko), [carsakiller](https://github.com/carsakiller)
- [Townlong Yak](https://www.townlong-yak.com/) - [Foxlit](https://www.townlong-yak.com/)
- [Wago Tools](https://wago.tools/) - [QartemisT](https://github.com/QartemisT)
- [Warcraft Wiki](https://warcraft.wiki.gg/) - [Kaydeethree](https://github.com/kaydeethree), [Surafbrov](https://warcraft.wiki.gg/wiki/User:Surafbrov)
- [WowAce](https://www.wowace.com/) - Kaelten
- [WoWInterface](https://wowinterface.com/) - [Cairenn](https://www.wowinterface.com/forums/member.php?u=6)
- [Wowprogramming](https://wowprogramming.com/) - [jnwhiteh](https://twitter.com/jnwhiteh)
- [WoW.tools](https://wow.tools/) - [Marlamin](https://github.com/Marlamin)  
&nbsp;
- **VS Code extension**: [ChrisKader](https://github.com/ChrisKader), [DakJaniels](https://github.com/DakJaniels), [thatnerdjosh](https://github.com/thatnerdjosh), [Yuyuli](https://www.curseforge.com/members/yuyuli)
- **Annotations**: [Kozoaku](https://github.com/Kozoaku), [Numy](https://github.com/Numynum), [Oppzippy](https://github.com/Oppzippy), [Snakybo](https://github.com/Snakybo), [Torhal](https://github.com/Torhal), [Wutname](https://github.com/Wutname1)
- **FrameXML mirrors**: [funkydude](https://github.com/funkydude), [Gethe](https://github.com/Gethe), [Meorawr](https://github.com/Meorawr), [Tekkub](https://github.com/tekkub)
- **Warcraft Wiki editors**: [DahkCeles](https://www.curseforge.com/members/dahkceles/projects), [Foxlit](https://www.townlong-yak.com/), [Iriel](https://warcraft.wiki.gg/wiki/Iriel), [Xelnath](https://warcraft.wiki.gg/wiki/Alexander_Brazie), [Numy](https://github.com/Numynum), [plusmouse](https://github.com/plusmouse)  
&nbsp;
- **Algalon & Datamine**: [Ghost](https://github.com/Ghostopheles)
- **BlizzardInterfaceResources**: [Resike](https://github.com/Resike)
- **DeadlyBossMods**: [Tandanu](https://github.com/emmericp), [MysticalOS](https://github.com/MysticalOS)
- **IntelliJ-IDEA-Lua-IDE-WoW-API**: [Ellypse](https://github.com/Ellypse)
- **WeakAuras**: [Buds](https://github.com/mrbuds), [Stanzilla](https://github.com/Stanzilla)  
&nbsp;
- [Andols](https://www.curseforge.com/members/andols/projects) for helping out with LuaSocket on Windows
- [ChrisKader](https://github.com/ChrisKade) for work on the extension and improving LuaLS annotations
- [Cidan](https://github.com/Cidan) for advocating LuaLS types and career advice
- [DahkCeles](https://www.curseforge.com/members/dahkceles/projects) for collaborating on the wiki and writing templates
- [Ferronn](https://github.com/ferronn-dev) for his crazy rabbit hole wowless project
- [Foxlit](https://www.townlong-yak.com/) for LuaDBC and developing Townlong Yak
- [Meorawr](https://github.com/Meorawr) 💙
- [Nevcairiel](https://github.com/Nevcairiel) for Ace3 and posting on WowAce threads
- [Numy](https://github.com/Numynum) for generating LuaLS annotations and documenting WoW API
- [Stanzilla](https://github.com/Stanzilla) for always supporting and getting us on beta lists
- [Yuyuli](https://www.curseforge.com/members/yuyuli) for kickstarting the initial EmmyLua project
