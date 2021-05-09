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

## Completion: Display Context (enforced)

![image](https://user-images.githubusercontent.com/1073877/117556717-2e9e1280-b06c-11eb-8cde-48c594933933.png)

`"Lua.completion.displayContext": 6` (default)

![image](https://user-images.githubusercontent.com/1073877/117555567-95b5ca00-b060-11eb-90d3-576aa0fa0d42.png)

`"Lua.completion.displayContext": 0` (changed)

![image](https://user-images.githubusercontent.com/1073877/117555531-5a1b0000-b060-11eb-915c-d3c5f43a1664.png)

## Hover: Enums Limit (enforced)

![image](https://user-images.githubusercontent.com/1073877/117556752-80469d00-b06c-11eb-9458-5be73d2f95d1.png)

`"Lua.hover.enumsLimit": 5` (default)

![image](https://user-images.githubusercontent.com/1073877/117557513-c7845c00-b073-11eb-997f-97fa15a32214.png)

`"Lua.hover.enumsLimit": 0` (changed)

![image](https://user-images.githubusercontent.com/1073877/117557542-02868f80-b074-11eb-9fbc-a94ef5c630a4.png)