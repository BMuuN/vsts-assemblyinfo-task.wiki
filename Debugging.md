To debug the task on your local environment ensure the following configuration is added to your `launch.json` file:
```
{
    // Use IntelliSense to learn about possible attributes.
    // Hover to view descriptions of existing attributes.
    // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
    "version": "0.2.0",
    "configurations": [
        {
            "type": "node",
            "request": "launch",
            "name": "Launch Net Framework",
            "protocol": "inspector",
            "envFile": "${workspaceFolder}/.env",
            "args": [ "./src/NetFramework/index.ts" ],
            "cwd": "${workspaceRoot}",
            "runtimeArgs": [ "-r", "ts-node/register" ],
            "internalConsoleOptions": "openOnSessionStart"
        },
        {
            "type": "node",
            "request": "launch",
            "name": "Launch Net Core",
            "protocol": "inspector",
            "envFile": "${workspaceFolder}/.env",
            "args": [ "./src/NetCore/index.ts" ],
            "cwd": "${workspaceRoot}",
            "runtimeArgs": [ "-r", "ts-node/register" ],
            "internalConsoleOptions": "openOnSessionStart"
        },
        {
            "type": "node",
            "request": "launch",
            "name": "Mocha All",
            "program": "${workspaceFolder}/node_modules/mocha/bin/_mocha",
            "args": [
                "-r",
                "ts-node/register",
                "--timeout",
                "999999",
                "--colors",
                "${workspaceFolder}/tests"
            ],
            "console": "integratedTerminal",
            "internalConsoleOptions": "neverOpen",
            "protocol": "inspector"
        },
        {
            "type": "node",
            "request": "launch",
            "name": "Mocha Current File",
            "program": "${workspaceFolder}/node_modules/mocha/bin/_mocha",
            "args": [
                "-r",
                "ts-node/register",
                "--timeout",
                "999999",
                "--colors",
                "${file}"
            ],
            "console": "integratedTerminal",
            "internalConsoleOptions": "neverOpen",
            "protocol": "inspector"
        },
        {
            "type": "node",
            "request": "launch",
            "name": "Launch Current File",
            "protocol": "inspector",
            "envFile": "${workspaceFolder}/.env",
            "args": [ "${relativeFile}" ],
            "cwd": "${workspaceRoot}",
            "runtimeArgs": [ "-r", "ts-node/register" ],
            "sourceMaps": true,
            "internalConsoleOptions": "openOnSessionStart"
        },
    ]
}
```
Once the configuration has been added you can start debugging by clicking `Debug (Ctrl+Shift+D)` in the explorer view, selecting either `Launch Net Framework` or `Launch Net Core` and then clicking the `Start Debugging` button.

Task parameters and values are defined within the `.env` file found at the root of the repository.  Alter values for each parameter and place breakpoints within the script to debug different scenarios.

> See the VS Code repo for additional launch recipes:  
https://github.com/Microsoft/vscode-recipes/tree/master/debugging-mocha-tests