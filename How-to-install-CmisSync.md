---

## On Windows (Vista or more recent):

1. Uninstall any other version of CmisSync
2. Install the [.NET Framework 4.5](http://msdn.microsoft.com/en-us/library/5a4x27ek.aspx)
3. Download CmisSync for Windows at http://CmisSync.com and install it

## Usage

* [Tutorial for Alfresco](http://cmissync.com/alfresco) ([French](http://cmissync.com/alfresco-fr), [Japanese](http://cmissync.com/alfresco-ja))
* [Tutorial for Nuxeo](http://cmissync.com/nuxeo) ([French](http://cmissync.com/nuxeo-fr))
* [Tutorial for SharePoint](http://cmissync.com/sharepoint)
* [Tutorial for Documentum](http://cmissync.com/documentum)

General tutorial:

1. After the setup wizard, you should see a red dog icon in the tray.
2. Right-click on it and choose "Add a remote folder..."
3. Enter the CMIS URL of your document server. If you don't know the CMIS URL, ask it to your server administrator.
4. Choose the remote folder you want to sync.
5. Choose where on the local disk you want to sync it to.
4. That's all! CmisSync should now start syncing.
5. Enjoy the content! New features are added every day, so [follow us on Twitter](https://twitter.com/CmisSync1) to be informed about the latest developments.

## Troubleshooting

### Installation failure

If installation fails, please [enable MSI debug](https://support.microsoft.com/kb/223300), reinstall, then find the installation log and send it to us at CmisSync@aegif.jp The log file can be found inside `AppData\Local\Temp`, for instance `C:\Users\nico\AppData\Local\Temp\CmisSync_20140213135800_0_CmisSync.msi.log` or similar (Note: Configure Windows to [show hidden files](http://windows.microsoft.com/en-us/windows/show-hidden-files), otherwise you might not see `AppData`).

### Crash or strange behavior

If CmisSync crashes or behaves strangely, please [create an issue report here](https://github.com/nicolas-raoul/CmisSync/issues/new).  
Please:

1. Attach the log file. CmisSync's log file can usually be found at `C:\Users\nico\AppData\Roaming\cmissync\debug_log.txt` (replace `nico` with your user name. Note: Configure Windows to [show hidden files](http://windows.microsoft.com/en-us/windows/show-hidden-files), otherwise you might not see `AppData`).
2. Does a `C:\Users\nico\AppData\Roaming\cmissync\xyz.cmissync` file gets created?
3. What Operating System do you use? (Windows, Mac, Linux) What version? (Vista, 7, ...) 32bit or 64bit?
4. What CMIS server (product and version) are you using? (if you know)
5. What version of CmisSync are you using? You can find out in "Control panel > Uninstall a program" or in the CmisSync "About" window:

![Show CmisSync version](http://i.imgur.com/PNndhdT.png)

Thanks a lot for helping improve CmisSync!

If you want to investigate further, you can watch the log in real-time using [BareTail](http://www.baremetalsoft.com/baretail/) or by typing the following command in PowerShell:

    Get-Content C:\Users\<YOUR-USER>\AppData\Roaming\cmissync\debug_log.txt -Wait

### If things break, how to reset?

If you want to reset everything locally, so that you can start again from scratch, please do the following:

1. Stop CmisSync.
2. Delete all folders under `C:\Users\nico\CmisSync` (replace `nico` with your user name). First make sure that all of your work is saved on the server or at another location than the one you delete.
3. Delete all of the files in the `C:\Users\nico\AppData\Roaming\cmissync\` folder (replace `nico` with your user name).
4. Start CmisSync.
5. You now have zero remote folders configured. Use the "Add remote folder" menu to add some.
