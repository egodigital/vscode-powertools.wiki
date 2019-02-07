To enhance your editor, you can register custom [commands](https://code.visualstudio.com/api/references/commands), which can be used from anywhere in the editor, by using the [API](https://code.visualstudio.com/api/references/vscode-api), e.g.

Create a `commands` section to the `settings.json` file in the `.vscode` sub folder of your workspace and add one or more entry:

```json
{
    "ego.power-tools": {
        "commands": {
            "myCommand": {
                "script": "my_command.js",
                "button": {
                    "text": "Click here to start the command."
                }
            }
        }
    }
}
```

For that example, create a `my_command.js` file in your `.vscode` folder and use the following skeleton:

```javascript
exports.execute = async (args) => {
    // args => https://egodigital.github.io/vscode-powertools/api/interfaces/_contracts_.workspacecommandscriptarguments.html

    // s. https://code.visualstudio.com/api/references/vscode-api
    const vscode = args.require('vscode');

    vscode.window.showInformationMessage(
        `Hello, from '${ args.command }'!`
    );
};
```

![demo-commands.gif](https://raw.githubusercontent.com/egodigital/vscode-powertools/master/img/demo-commands.gif)

## Settings

| Name | Description | Required? | 
| ---- | ----------- | :-------: |
| `button` | Defines an optional button, which executes the command. | no |
| `description`<sup>*</sup> | A description for the command. | no |
| `forFile` | Indicates if that command can be executed for a current or selected file or not (s. [File explorer and context menus](#file-explorer-and-context-menus)). Default: `(false)` | no |
| `forFolder` | Indicates if that command can be executed for a current or selected folder or not (s. [File explorer and context menus](#file-explorer-and-context-menus)). Default: `(false)` | no |
| `if` | (JavaScript) Code that checks if command is available or not. s. [Conditional Settings](Conditional%20Settings) | no |
| `importValues` | Defines a list of properties, which uses [(external) values](Values) for itself. s. [Import Settings](Import%20Settings) | no |
| `name`<sup>*</sup> | The (display) name for the GUI. | no |
| `onCreated` | The (JavaScript) code to executed after command has been created. s. [Executable Settings](https://github.com/egodigital/vscode-powertools/wiki/Executable-Settings#oncreated-and-ondestroyed) | no |
| `onDestroyed` | The (JavaScript) code to executed after command has been destroyed. s. [Executable Settings](https://github.com/egodigital/vscode-powertools/wiki/Executable-Settings#oncreated-and-ondestroyed) | no |
| `options` | Options for the script. | no |
| `platforms` | A list of one or more platform IDs, where the button should be available on. s. [process.platform](https://nodejs.org/api/process.html#process_process_platform) | no |
| `script`<sup>*</sup> | The path to the script that should be invoked. Relative paths will be mapped to the `.vscode` sub folder of the workspace or the `.vscode-powertools` sub folder inside the current user's home directory. | yes |

<sup>* supports [placeholders](Values)</sup>

### button

| Name | Description | Required? | 
| ---- | ----------- | :-------: |
| `color`<sup>*</sup> | The RGB text color. | no |
| `isRight` | Display button one the right side or not. Default: `(false)` | no |
| `priority` | A (numeric) value that defines the priority, the button should be displayed with. | no |
| `text`<sup>*</sup> | The (display) text. | no |
| `tooltip`<sup>*</sup> | The tooltip text. | no |

<sup>* supports [placeholders](Values)</sup>

### File explorer and context menus

If you want to make one or more commands available in an active editor, the file explorer or a context menu of an editor, set `forFile` and/or `forFolder` to `(true)`.

Choose `Execute Power Command` (or `Power Tools: Execute Power Command` from command palette) to execute a command.

![File explorer and context menus](https://raw.githubusercontent.com/egodigital/vscode-powertools/master/img/demo-commands2.gif)

For example, add the following entry to your `settings.json` inside your workspace's sub folder `.vscode`:

```json
{
    "ego.power-tools": {
        "commands": {
            "myCommand": {
                "script": "my_command.js",

                "forFile": true,
                "forFolder": true
            }
        }
    }
}
```

Then create a `my_command.js` file in the same directory and use the following skeleton:

```javascript
exports.execute = async (args) => {
    // args => (if file) https://egodigital.github.io/vscode-powertools/api/interfaces/_contracts_.workspacecommandscriptargumentsforfiles.html
    //         (if folder) https://egodigital.github.io/vscode-powertools/api/interfaces/_contracts_.workspacecommandscriptargumentsforfolders.html

    // https://code.visualstudio.com/api/references/vscode-api
    const vscode = args.require('vscode');

    if (args.file) {
        // file => vscode.Uri

        vscode.window.showInformationMessage(
            `File: '${ args.file }'`
        );
    } else if (args.folder) {
        // folder => vscode.Uri

        vscode.window.showInformationMessage(
            `Folder: '${ args.folder }'`
        );   
    }
};
```

If a command is executed for a folder, the `args` argument of a script implements the [GlobalCommandScriptArgumentsForFolders](https://egodigital.github.io/vscode-powertools/api/interfaces/_contracts_.globalcommandscriptargumentsforfolders.html) / [WorkspaceCommandScriptArgumentsForFolders](https://egodigital.github.io/vscode-powertools/api/interfaces/_contracts_.workspacecommandscriptargumentsforfolders.html) interfaces, otherwise [GlobalCommandScriptArgumentsForFiles](https://egodigital.github.io/vscode-powertools/api/interfaces/_contracts_.globalcommandscriptargumentsforfiles.html) / [WorkspaceCommandScriptArgumentsForFiles](https://egodigital.github.io/vscode-powertools/api/interfaces/_contracts_.workspacecommandscriptargumentsforfiles.html).
