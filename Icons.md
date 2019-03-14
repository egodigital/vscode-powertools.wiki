# Icons

GUI elements, like buttons or quick picks (item selectors), are able to use [icons](https://octicons.github.com/).

The format of an icon placeholder is: `$(ICON-NAME)`

The following settings create a button with [pencil](https://octicons.github.com/icon/pencil/) icon as prefix for its label:

```json
{
    "ego.power-tools": {
        "buttons": [
            {
                "text": "$(pencil)  Open In Notepad",
                "action": {
                    "type": "shell",
                    "command": "\"notepad.exe\" \"${activeFile}\"",
                    "wait": false
                }
            }
        ]
    }
}
```
