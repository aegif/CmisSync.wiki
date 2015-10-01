CmisSync can be run without the UI.

Usage: `CmisSync.Console.exe`

It runs only one synchronization cycle. To synchronize every 5 minutes for instance, please call `CmisSync.Console.exe` from a scheduling software like [cron](https://en.wikipedia.org/wiki/Cron) on Linux/Mac and [Scheduled Tasks](http://windows.microsoft.com/en-US/windows/schedule-task#1TC=windows-7) on Windows.

You can also choose a particular synchronized folder(s):
```
CmisSync.Console.exe MyFolder
CmisSync.Console.exe MyFolder1 MyFolder2
```
The identifiers can be found in your config.xml file.

To configure new synchronized folders, you can either:

- Start the normal CmisSync GUI and use the Add Synchronized Folder wizard
- Use the wizard on another computer and copy the XML file (you will need to edit the password)
- Write the XML from scratch (generate a sample one with the wizard to see how it is structured)
