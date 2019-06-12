# PHPStorm

## Multiple cursors / carets
Press and release `Ctrl`. Whilst holding down `Ctrl` use up or down arrow to add caret above or below current caret(s).

https://www.jetbrains.com/help/rider/Multicursor.html

## PowerShell with PHPStorm
In PHPStorm select `File > Settings` then search for Terminal or go to `Tools > Terminal`
In **Application settings** change **Shell path** to `powershell`

# PowerShell
## Unique command history
To make it easier to scroll to previous commands you can make the command history unique by using:
````
Set-PSReadLineOption –HistoryNoDuplicates
````
You will need to run the command every time you start PowerShell. See [Create configuration](#create-configuration) how to setup a custom config to automatically run commands.

## Create configuration
You can run this command on startup from a configuration file.

1. Test whether you've got one setup already by running:
````
test-path $profile
````
If the above returns true skip to step 3. otherwise proceed.

2. Create a new configuration file
````
new-item -path $profile -type file –force
````
3. You can now edit the file using (or any favourite editor) and add your custom configuration.
````
notepad $profile
````
_Referenced:_
* https://stackoverflow.com/questions/1438772/powershell-history-how-do-you-prevent-duplicate-commands
* https://www.howtogeek.com/50236/customizing-your-powershell-profile/
