## Runtime: Version
This setting is not enforced in case someone uses different Lua versions and did not enable this extension for only specific workspaces.

`"Lua.runtime.version": "Lua 5.1"` (default is 5.4)

![image](https://user-images.githubusercontent.com/1073877/117556285-6fdff380-b067-11eb-81de-87870cc8640a.png)

## Load Frame XML

If you don't use a lot of [FrameXML](https://github.com/Ketho/vscode-wow-api/tree/master/EmmyLua/FrameXML) globals, disable this to declutter fuzzy search when completing code.

![image](https://user-images.githubusercontent.com/1073877/117556593-dd415380-b06a-11eb-8c6c-b258fac7e051.png)

`"wowAPI.emmyLua.loadFrameXML": true` (default)

![image](https://user-images.githubusercontent.com/1073877/117556795-095dd400-b06d-11eb-8e82-bf08d3b7529b.png)

`"wowAPI.emmyLua.loadFrameXML": false`

![image](https://user-images.githubusercontent.com/1073877/117556794-0662e380-b06d-11eb-80f7-30a28788ffc4.png)

## Completion: Show Params

This setting was added in `sumneko.lua` 1.21.0 (2021-05-07). The suggestion details tooltip (toggled with `Ctrl-Space`) might serve less of a purpose with this enabled.

![image](https://user-images.githubusercontent.com/1073877/117556562-876cab80-b06a-11eb-9083-2b9fd96fe7f2.png)

`"Lua.completion.showParams": true` (default)

![image](https://user-images.githubusercontent.com/1073877/117556630-37421900-b06b-11eb-80de-4d1dac1802de.png)

`"Lua.completion.showParams": false`

![image](https://user-images.githubusercontent.com/1073877/117556436-50e26100-b069-11eb-9b08-32ee98ef235d.png)
