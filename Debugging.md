To debug the task on your local environment ensure the following configuration is added to your `launch.json` file within Visual Studio Code:
```
"configurations": [
    {
        "type": "PowerShell",
        "request": "launch",
        "name": "PowerShell Launch TestScript",
        "script": "./TestScript.ps1",
        "args": [],
        "cwd": "./TestScript.ps1"
    },
]
```
Once the configuration is added you can start debugging by clicking `Debug (Ctrl+Shift+D)` in the explorer view and then clicking the `Start Debugging` button.  Once the debug environment has initialised the script `TestScript.ps1` is executed which will invoke the main task script `ApplyAssemblyInfo.ps1`.  Place breakpoints within the main task script and alter test data contained in the test script to begin debugging the extension.