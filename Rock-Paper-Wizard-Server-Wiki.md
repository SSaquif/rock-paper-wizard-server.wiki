# Rock-Paper-Wizard-Server wiki!

## For debugging in VS code

Add a `launch.json` file under your `.vscode` folder of your workspace with the following

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "node",
      "request": "launch",
      "name": "Launch Rock Paper Wizard Server",
      "program": "${workspaceFolder}/build/index.js",
      "preLaunchTask": "npm: build - rock-paper-wizard-server",
      "outFiles": ["${workspaceFolder}/build/**/*.js"],
      "skipFiles": ["<node_internals>/**", "node_modules/**"],
      "console": "integratedTerminal"
    }
  ]
}
```


