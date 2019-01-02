# [Home](Home) :: Conditional Settings

Many settings support an `if` property, which, when defined, executes (JavaScript) code to check if a condition matches or not.

The following example, runs an `npm install` on [startup](https://github.com/egodigital/vscode-powertools/wiki/Startups), only if `node_modules` folder does not exist.

```json
{
    "ego.power-tools": {
        "startup": [
            {
                "command": "npm install",

                "if": " !$fs.existsSync( $v['workspaceRoot'] + '/node_modules' ) "
            }
        ]
    }
}
```

Keep in mind: Any code needs to be executed synchronously and does NOT support async patterns, like [Promises](https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/Promise)!

## Constants

### $v

All available [values](Values) as key/value pair.

```javascript
!$fs.existsSync( $v['workspaceRoot'] + '/node_modules' )
```

## Functions

### $r( moduleId )

Can (also) access any [module of that extension](https://github.com/egodigital/vscode-powertools/blob/master/package.json).

```javascript
$r('moment').utc().format('YYYY-MM-DD') === '1979-09-05'
```

## Modules

| Name | Description |
| ---- | ---- |
| `_` | [lodash](https://lodash.com/) |
| `$fs` | [fs-extra](https://github.com/jprichardson/node-fs-extra) |
| `$h` | [vscode-helpers](https://github.com/mkloubert/vscode-helpers) |
| `$m` | [Moment.js](https://momentjs.com) with [timezone support](https://momentjs.com/timezone/) |
| `$p` | [Node.js path module](https://nodejs.org/api/path.html) |
| `$vs` | [Visual Studio Code API](https://code.visualstudio.com/api/references/vscode-api) |
