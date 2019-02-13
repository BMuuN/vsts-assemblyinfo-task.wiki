## Prerequisite
Before you can dive in and begin debugging the extension there are a hand-full of tasks required to configure your local developer environment.

1) Clone the repository to your local machine.
1) Edit `INPUT_PATH` in all the `*.env` files to point to your working directory.
1) Ensure the `tasks.json` and `launch.json` configurations below exist in their respective files within the `.vscode` directory.
1) Ensure the [TFS CLI](https://docs.microsoft.com/en-us/azure/devops/extend/get-started/node?view=azure-devops) is installed by running `npm install -g tfx-cli`
1) Install all required npm modules by running `npm install` 

Now that all the modules have been installed and our environment is configured we can begin debugging by:
1) Open the project with Visual Studio Code.
1) Clicking `Debug (Ctrl+Shift+D)` in the explorer view.
1) Selecting either `Launch Net Framework` or `Launch Net Core`.
1) Clicking the `Start Debugging` button.

Task parameters and values are defined within the `.env` file found at the root of the repository.  Alter values for each parameter and place breakpoints within the script to debug different scenarios.

> See the VS Code repository for additional launch recipes:  
https://github.com/Microsoft/vscode-recipes/tree/master/debugging-mocha-tests

## Tasks.json
Ensure the following configuration is added to your `tasks.json` file:
```
{
    "version": "2.0.0",
    "tasks": [
        {
            "label": "Build TypeScript",
            "command": "tsc",
            "type": "shell",
            "args": [
                "-p",
                "."
            ],
            "presentation": {
                "reveal": "never"
            },
            "problemMatcher": "$tsc"
        },
        {
            "type": "typescript",
            "tsconfig": "tsconfig.json",
            "problemMatcher": [
                "$tsc"
            ]
        }
    ]
}
```

## Launch.json
Ensure the following configuration is added to your `launch.json` file:
```
{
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