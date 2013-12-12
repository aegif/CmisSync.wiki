First step for any platform: Modify the version number in `CmisSync/CmisSync.Lib/Defines.cs` (and `CmisSync/CmisSync.Lib/StaticDefines.cs`?).
# Windows

To create a Windows installer package (MSI), you will need to install [WiX 3.5](http://wix.sourceforge.net/) (restart required).

First, go to directory `CmisSync\Windows` and modify the version number in `CmisSync.wxs` too.  
Then, go to the same folder in a command terminal and run:

```
build installer
```

This will create `CmisSync.msi` in the same directory.  
Rename it to `CmisSync_<version>.msi`.

# Linux RPM

1. Copy DotCMIS.dll from external location to Extras/
2. Run `make dist` (this produces a tar.bz2 archive)
3. Run `rpmbuild -ta cmissync-<version>.tar.bz2`

# Linux DEB

TODO

# Mac

To create the <tt>CmisSync.app</tt> Mac bundle, make sure the project is focused in Monodevelop, select <tt>Project</tt> from the menu bar and click <tt>"Create Mac Installer..."</tt>. Make sure to select <tt>Don't link assemblies</tt>.

Save the <tt>CmisSync.app</tt> somewhere. We need to copy some files over:

```
cp CmisSync/Mac/config CmisSync.app/Contents/MonoBundle/config
cp /Library/Frameworks/Mono.framework/Versions/Current/lib/libintl.dylib CmisSync.app/Contents/Resources
```

**Note:** Adjust `CmisSync.app/Contents/Resources` to where you saved the bundle.

Now you have a working bundle that you can run by double-clicking.