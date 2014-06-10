---

## On Mac (OS X 10.8 or more recent):

1. Install the [MonoRuntime](http://download.mono-project.com/archive/3.4.0/macos-10-x86/MonoFramework-MRE-3.4.0.macos10.xamarin.x86.pkg).
2. Download the latest `CmisSync_xxx.dmg` file from the [Downloads page](https://bitbucket.org/Nicolas_Raoul/cmissync/downloads).
3. Open the downloaded file, and copy the `CmisSync.app` to `Applications` folder.
4. Run the `CmisSync.app`.

## Usage

* [Tutorial for Alfresco](http://cmissync.com/alfresco) ([French](http://cmissync.com/alfresco-fr), [Japanese](http://cmissync.com/alfresco-ja))
* [Tutorial for Nuxeo](http://cmissync.com/nuxeo) ([French](http://cmissync.com/nuxeo-fr))
* [Tutorial for SharePoint](http://cmissync.com/sharepoint)
* [Tutorial for Documentum](http://cmissync.com/documentum)

1. After the setup wizard, you should see a gear-like icon in the tray.
2. Click on it and choose "Add a CMIS folder..."
3. Enter the details of your CMIS repository. If you don't know the repository id, you can use [CMIS Explorer](http://code.google.com/p/cmis-explorer) to find out. This part will be made much simpler in the future.
4. That's all! CmisSync should now be download the folders/files, and will update your local copy with any new content added server-side.
5. Enjoy the content! Up-syncing is not supported yet. New features are added every day, so [follow us on Twitter](https://twitter.com/CmisSync1) to be informed about the latest developments.

## Troubleshooting

### Crash or strange behavior

If CmisSync crashes or behaves strangely, please [create an issue report here](https://github.com/nicolas-raoul/CmisSync/issues/new).  
Please:

1. Attach the log file. CmisSync's log file can usually be found at `/Users/nico/.config/cmissync/debug_log.txt` (replace `nico` with your user name. Note: To open the folder, use the Finder's `Go`-`Go to Folder...` command, and enter `~/.config/cmissync`)  
2. Does a `/Users/nico/.config/cmissync/*.cmissync` file gets created?
3. What Operating System do you use? (Windows, Mac, Linux) What version? (Vista, 7, ...) 32bit or 64bit?
4. What CMIS server (product and version) are you using? (if you know)

Thanks a lot for helping improve CmisSync!

If you want to investigate further, typing the following command in Terminal:

    tail -f ~/.config/cmissync/debug_log.txt

### If things break, how to reset?

If you want to reset everything locally, so that you can start again from scratch, please do the following:

1. Stop CmisSync.
2. Delete all folders under `/Users/nico/CmisSync` (replace `nico` with your user name). First make sure that all of your work is saved on the server or at another location than the one you delete.
3. Delete all of the files in the `/Users/nico/.config/cmissync/` folder (replace `nico` with your user name).
4. Start CmisSync.
5. You now have zero remote folders configured. Use the "Add remote folder" menu to add some.
