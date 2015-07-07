Note: This procedure will remove the local content of your computer's CmisSync folder. It will not delete anything on the server.

### How to reset CmisSync settings on Windows

0. Stop CmisSync
1. Open your home folder in Windows Explorer (for instance `C:\Users\Nicolas`)
2. Delete the folder called `CmisSync` (backup any document that is not saved on the server already)
3. Navigate to `C:\Users\Nicolas\AppData\Roaming\cmissync` (it is hidden by default, so you have to [show hidden files](http://windows.microsoft.com/en-us/windows-vista/show-hidden-files))
4. Navigate to `Roaming`
5. Delete the `cmissync` folder.

### How to reset CmisSync settings on Mac/Linux

First, stop CmisSync.

Then delete the `~/CmisSync` and `~/.config/cmissync` directories.  
You can do this via a file explorer, or by typing the following commands in a terminal:

```
rm -rf ~/CmisSync
rm -rf ~/.config/cmissync
```