OmitFiles uses JSON to define the tokens, filters, and file paths used for filtering. The required elements are very simple and generaly self explanatory. 

```
[{
		"file": "plugins/DiscordSRV/config.yml",
		"filter": "&Replacement1&",
		"key": "Secret_Token1"
	},
	{
		"file": "plugins/DiscordSRV/config.yml",
		"filter": "&Replacement2&",
		"key": "Secret_Token2"
	},
	{
		"file": "plugins/DiscordSRV/config.yml",
		"filter": "&Replacement3&",
		"key": "Secret_Token3""
	}
]
```
## "file"
The file element is your configuration files relative path from the directory containing the jar. For use in Minecraft Spigot the easiest setup is to place the OmitFiles jar in the main server directory that contains your server jar then each config file would look like this `plugins/<PluginFolder>/config.yml` or `plugins/<PluginName.yml>`.

## "filter"
The filter element is what OmitFiles will replace your token with. This is also the value that will appear if you commit the files to git after using the jar. This has to be a unique value within the document. There are some weird cases where it being unique is hard or almost impossible but there are ways to get around those limitations.

## "key"
The key element should be the secret token or password that the plugin or program uses to run. This could be the password to a database, api key, or bot token. This will be what is shown as you start the server/program and will not be commitred to git if you use the program corectly.

