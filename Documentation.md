## Getting Started

The hibzz.console package is a tool and framework used to add an in-game console for games made in Unity. This package can be installed in the Unity Package Manager using the following git URL.

```
https://github.com/Hibzz-Games/com.hibzz.console.git
```

Once the package is installed, navigate to `Packages > hibzz.unity.console > Prefabs` and drag and drop the `DeveloperConsole` to the preferred scene. Note that there can be only one instance of the console and any instances added will be removed automatically when entering play mode. Just to be safe, press the ***"Scan for Commands"*** button from the unity inspector so that the console is up to date on all commands.

By default, the Slash button (`/`) is used as the prefix and to activate the console from the keyboard. This can be modified easily in the prefab. You may also change the default log color from here.

<br>

## Creating custom commands
Creating custom commands is a two-step process: Creating the custom console command script, then creating the console command asset. Below is a template on how to format a custom command script while using the hibzz.console framework.

```c#
using UnityEngine;
using Hibzz.Console;

[CommandTooltip("Tooltip for what this console command does goes here")]        // optional
[CreateAssetMenu(fileName = "exampleCmd", menuName = "Console/Custom/Example")] // creates an asset menu from which the console command asset can be created
public class CustomCommandExample : ConsoleCommand
{
	// default constructor is used to set the default values when creating the console command asset
	public CustomCommandExample()
	{
		CommandWord = "example";    // by default /example is used to execute the command
		RequiresAdminAccess = true; // by default this command can only be executed when the player has admin access
		IncludeInScan = true;       // by default this command gets included in automatic command scan
	}

	// whenever the player enters the command, this function is called with a list of space-separated strings as args
	public override bool Process(string[] args)
	{
		DeveloperConsoleUI.Log("example message with first args = " + args[0]); // Prints the message with the first args in default color
		DeveloperConsoleUI.Log("Yellow Message", Color.yellow);                 // Prints the message in yellow color
		return true;                                                            // if the command executes successfully return true, else false
	}
}

```

The next step is to create the console command asset. To do so, go to the asset browser and right-click and navigate to the create menu. From there you can navigate through the dropdown lists as specified in the `menuName` in the script above. Here is a [reference image](https://user-images.githubusercontent.com/37605842/124120843-da267a80-da91-11eb-9f74-18eb032d8bc0.png) that represents how to navigate and create the example console command asset scripted above.

After creating the console command asset, the asset lets the users modify the commands how they want. By default, the users can change the Command Word, choose if they want to mark the asset as an admin-only command, or if they want to mark the asset to be ignored in the automatic scan. While writing the custom command scripts, the users can also specify additional properties like the `password` field in the built-in console command called `AdminPassword`. 

<br>

## Built-in console commands
Here is a list of built-in commands available with hibzz.console:
- /clear - clears the console logs
- /version - prints the version of the game
- /console.help - prints a link to the hibzz.console github repository
- /admin <password> - when a matching password is entered, grants admin access to the console
- /admin revoke - revokes admin access to the console commands

*Note: `Packages > hibzz.unity.console > Commands` stores the built-in commands. Here you may mark a console command to be not included in the automatic scan.*

<br>

## API Functions
`DeveloperConsoleUI.Log("Message");` - Prints the message

`DeveloperConsoleUI.Log("Message", Color.green);` - prints the message with the given color

`DeveloperConsoleUI.Clear();` - clears the console log

`DeveloperConsoleUI.instance.DeveloperConsole.RequestAdminAccess();` - Grants console admin access

`DeveloperConsoleUI.instance.DeveloperConsole.RevokeAdminAccesss();` - Revokes console admin access