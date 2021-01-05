Welcome to the Windows-Frameless-Terminal wiki!

Windows Frameless Terminal will be refereed as 'WFT' throughout this page. WFT reads the configuration file within its start directory. Name of the config file is `config.json` and it is stored at the same directory level as the application executable.


***
## Elements

| Command | Description | Mandatory 
| --- | --- | --- |
`processName` |  Sets the name of the process that will be used. You can obtain this information by clicking into the running exectuable from the task manager and then going right click and then 'Details' | <b>X</b>
`moveKey` | Sets the window move key. Keys are solely represented in strings. 'Up', 'Down', 'LeftCtrl' are just one of the examples. | <b>X</b>
`staticWidth` | Sets the width of the terminal. | <b>X</b>
`staticHeight` | Sets the height of the terminal. | <b>X</b>


## Example Configuration file (1.2)
`{ "processName": "mintty", "moveKey": "LeftAlt", "staticWidth": 900, "staticHeight": 700}`

## Example Configuration file OLD
`{
  "processName": "mintty",
  "moveKey": "LeftAlt"
}`

