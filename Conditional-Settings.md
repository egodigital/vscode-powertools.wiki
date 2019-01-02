# [Home](Home) :: Conditional Settings

Many settings support an `if` property, which, when defined, executes (JavaScript) code to check if a condition matches or not.

The following example, runs an `npm install` on [startup](https://github.com/egodigital/vscode-powertools/wiki/Startups), only if `node_modules` folder does not exist.

```json
{
    "ego.power-tools": {
        "startup": [
            {
                "command": "npm install",
                "if": " !$fs.existsSync( $v['workspaceRoot'] + '/node_modules' ) ",
                "type": "shell"
            }
        ]
    }
}
```

