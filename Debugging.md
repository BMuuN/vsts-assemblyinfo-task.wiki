To debug the task in your local environment ensure the following configuration is added to your `launch.json` file within Visual Studio Code `launch.json` config:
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
Once the configuration is added you can start debugging by clicking `Debug (Ctrl+Shift+D)` in the explorer view and then clicking the 'Start Debugging' button.