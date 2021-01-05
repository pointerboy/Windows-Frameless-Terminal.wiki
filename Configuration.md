Welcome to the Windows-Frameless-Terminal wiki!

Windows Frameless Terminal will be refereed as 'WFT' throughout this page. WFT reads the configuration file within its start directory. Name of the config file is `config.json` and it is stored at the same directory level as the application executable.


***
## Elements

| Command | Description |
| --- | --- |
| git status | List all new or modified files |
| git diff | Show file differences that haven't been staged |
`processName` - Sets the name of the process that will be used. You can obtain this information by clicking into the running exectuable from the task manager and then going right click and then 'Details'<br>
`moveKey` - Sets the window move key. Keys are solely represented in strings. 'Up', 'Down', 'LeftCtrl' are just one of the examples.

`staticWidth` - Sets the width of the terminal.<br>
`staticHeight` - Sets the height of the terminal.<br>

## Example Configuration file
`{
  "processName": "mintty",
  "moveKey": "LeftAlt"
}`
